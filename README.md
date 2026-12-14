# 보호소 동물 입양까지 걸리는 일수 예측 (Austin Animal Center)

입소 시점 정보(종, 품종, 나이, 성별, 입소 사유 등)로 입양까지 걸린 일수를 예측하고,
예측이 14일을 넘으면 '장기 체류 위험' 동물로 판정한다.

데이터: Kaggle `austin-animal-center-shelter-intakes-and-outcomes`의 `aac_intakes_outcomes.csv` (gzip 압축)

## 폴더 구조

```
aac-adoption-days/
├── AAC_adoption_days.ipynb
├── data/
│   └── aac_intakes_outcomes.csv.gz   (압축 풀지 말 것)
├── requirements.txt
└── README.md
```

## 실행 방법 (Colab)

1. Colab에서 **파일 → 노트북 열기 → GitHub** 탭을 누르고 `https://github.com/yonpal0808/aac-adoption-days`를 입력한 뒤 `AAC_adoption_days.ipynb`를 연다.
   (또는 이 저장소의 `AAC_adoption_days.ipynb`를 내려받아 **파일 → 노트북 업로드**로 열어도 된다.)
2. **런타임 → 모두 실행**을 누른다.

데이터는 노트북 두 번째 셀이 이 저장소를 자동으로 clone해서 `aac-adoption-days/data/`에서 읽으므로 따로 올릴 필요가 없다. 실행은 약 3~5분 걸린다.

## 결과 (2017년 이후 입소 데이터로 테스트)

- 일수 예측: LightGBM MAE 16.05일 (중앙값 기준선 20.17일)
- 장기 체류 위험 판정: 재현율 75.4%, 정밀도 64.6%
