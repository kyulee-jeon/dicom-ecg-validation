# dicom-ecg-validation

MIMIC-IV-ECG (DICOM 변환본) 위에서 STEMI 검출 모델을 검증한다.
같은 검증을 두 가지 방식으로 수행한 노트북 두 개가 있다.

| 노트북 | 획득 메타데이터 출처 |
|---|---|
| [`mimic-stemi_validation_260408.ipynb`](mimic-stemi_validation_260408.ipynb) | **DICOM 파일 헤더** |
| [`mimic-stemi_validation_cdm_260814.ipynb`](mimic-stemi_validation_cdm_260814.ipynb) | **MI-CDM (`mimiciv-micdm`) 테이블** |

모델(`0_model-best.h5`), 리드 구성(I·II·V1–V6), 입력 형태((N, 5000, 8) μV),
지표(AUROC·AUPRC) 는 두 노트북이 동일하다.

## CDM 버전이 다른 점

원본의 `read_dcm()`은 파일을 열어 `ChannelSensitivity`, `ChannelLabel`,
`NumberOfWaveformSamples`를 꺼낸다. 셋 다 MI-CDM에 DICOM 어휘 concept으로 이미
들어 있으므로, CDM 버전은 쿼리 한 번으로 코호트 전체의 값을 받고 파일에서는
파형 바이트만 읽는다.

| | 원본 | CDM 버전 |
|---|---|---|
| 코호트 | `pd.read_csv(io_machine_..._label.csv)` | `SELECT ... FROM image_occurrence` |
| 진폭 보정 | `c.ChannelSensitivity` (파일) | concept `2128002416` |
| 기준선 | (미반영) | concept `2128002419` |
| 리드 순서 | `c.ChannelLabel` (파일) | concept `2128002410`, `image_feature_value_order` 순 |
| 길이 / 채널 수 | `sq.NumberOfWaveformSamples` (파일) | concept `2128002405` / `2128002404` |
| 파형 | `np.frombuffer(sq.WaveformData)` | 동일 |
| 추론 · 지표 | `model.predict` / sklearn | 동일 |

라벨(`stemi_label`)만 여전히 CSV에서 온다 — STEMI 결과는 CDM에 없다.

## 두 노트북이 같은 답을 내는가

같은 레코드에 대해 예측값을 직접 비교한다 (CDM 노트북 마지막 셀).

```
비교 레코드        : 300
max |diff|         : 0.000e+00
0.5에서 라벨 뒤집힘 : 0.0000
AUROC  CDM 버전    : 0.7991
AUROC  원본        : 0.7991   (같은 부분집합)
```

`(raw + baseline) × sensitivity × 1000` 이 원본의 `raw * sens * 1000` 과 같은
결과를 내고, CDM 값이 파일 헤더 값과 일치하기 때문이다. CDM 노트북은 그 일치를
표본 검사로 확인한다 (50건 × 8개 필드 = 400회 비교, 불일치 0건).

## CDM 버전에서 추가로 드러나는 것

1. **라벨 없는 ECG 71,008건.** CSV로 시작하면 분모가 CSV라 이 숫자가 보이지 않는다.
   (`image_occurrence` ECG 796,617 → 라벨 조인 725,609)
2. **탈락 사유.** 원본은 `error_mask` 개수만 남는다. CDM 버전은 파일을 열기 전에
   테이블 값으로 판정하고 사유를 남긴다 — `image_feature` 68행 아님(ETL 결손),
   채널별 단위/샘플레이트 불일치, 필요한 리드 없음, 길이 불일치 등.
3. **`Filter Low Frequency`가 이미 조회돼 있다.** 전수 기준 0.005 / 0.0005 / 0.05 Hz가
   79.7 / 13.9 / 6.4%. 고역통과 차단주파수는 ST 분절 형태를 바꾸고, 그것이 STEMI
   판정이 읽는 특징이다. 환자의 30.8%가 서로 다른 설정의 ECG를 함께 가지므로
   환자 단위 보정은 불가능하고 acquisition 단위 층화만 유효하다.

## 주의: 리드 순서

이 ETL의 채널 순서는 관례와 다르다.

```
I | II | III | aVR | aVF | aVL | V1 | V2 | V3 | V4 | V5 | V6
                     ^^^^^^^^^  aVL/aVF가 통상 순서와 뒤바뀜
```

두 노트북 모두 라벨로 인덱싱하므로 영향이 없다. 위치로 자르면 조용히 틀린다.
ECGFounder의 `dataset.py`도 MIMIC에 대해 같은 재정렬을 손으로 하고 있다.

또한 MI-CDM은 리드 라벨을 표준 concept으로 정규화해 저장하므로, 값을 어느 컬럼에서
읽느냐에 따라 이름이 다르다 (`value_source_value` → `'V1'`,
`value_as_concept_name` → `'Lead site V1'`). CDM 노트북은 정규화 함수를 하나 둔다.

## 실행

```bash
export MICDM_HOST=127.0.0.1
export MICDM_DB=mimiciv-micdm
export MICDM_USER=<user>
export MICDM_PW=<password>
jupyter lab mimic-stemi_validation_cdm_260814.ipynb
```

`LIMIT`으로 표본 크기를 정한다. `None`이면 전수 725,609건이며, 파일이 s3fs
마운트에 있는 경우 약 2시간이 걸린다 (48 스레드 기준 ~140 rec/s).

### 쿼리 배치에 관한 주의

디코드 계획 쿼리는 `image_occurrence_id` 배열을 **500건씩 나눠** 보낸다.
`= ANY(수천 개)` 를 그대로 넘기면 PostgreSQL이 `measurement`
(이 DB에서 496,143,152행) 의 인덱스를 버리고 순차 스캔으로 계획을 바꾼다.

## 데이터

- ECG: MIMIC-IV-ECG DICOM 변환본
- CDM: `mimiciv-micdm` (OMOP CDM + MI-CDM 영상 확장: `image_occurrence`, `image_feature`)
- 라벨: `io_machine_measurement_label_260310.csv` — 장비 자동판독 기반 STEMI,
  8,723 STEMI / 720,316 control
- 모델: `ECG_STEMI/ami_model/0_model-best.h5` — 8리드 CNN, 입력 (5000, 8) μV, 2-class softmax
