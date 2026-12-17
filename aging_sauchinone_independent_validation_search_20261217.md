# sauchinone 독립 검증 자료 탐색과 한계

## 연구 목표와 대상 기준

기존 분석에서 제기된 sauchinone의 노화 인간 피부 섬유아세포 처리 반응을 독립 자료의 전 유전자 발현과 생존율로 검증하고자 했다. 기존 분석: [aging_VAMP8_posthoc_20261217.xlsx](https://github.com/NewtechforLife/TH-Lab-Bird/blob/main/aging_VAMP8_posthoc_20261217.xlsx).

대상은 같은 물질을 처리한 인간 피부 진피 섬유아세포의 독립 연구 또는 독립 기증자 자료로 한정했다. 처리군과 대조군을 구분할 수 있어야 하고, 전 유전자 발현 원자료 및 생존율 자료와 처리 조건을 확인할 수 있어야 한다. 다른 세포 종류나 모델, 검사법은 조건이 다른 근거로 따로 취급한다.

## 탐색 결과

- [ArrayExpress sauchinone 검색](https://www.ebi.ac.uk/biostudies/arrayexpress/studies?query=sauchinone)에서는 일치하는 연구가 없었다. 이는 이 검색에서의 결과이지 다른 모든 저장소에 자료가 없다는 증명은 아니다.
- [BioStudies 전체 sauchinone 검색](https://www.ebi.ac.uk/biostudies/studies?query=sauchinone)의 8건은 문헌 기록이다. 그중 [S-EPMC11939387](https://www.ebi.ac.uk/biostudies/europepmc/studies/S-EPMC11939387)은 이미 검토한 Kuk 등의 [동일 논문](https://pmc.ncbi.nlm.nih.gov/articles/PMC11939387/)의 다른 색인이며 독립 연구가 아니다.
- Kuk 등 논문은 노화 피부 섬유아세포에 sauchinone 1 μM 또는 DMSO 대조를 12일 처리하고 RNA-seq 생물학적 반복 3개를 수행했다고 기술한다. 독립 기증자 수와 발현 원자료 등록번호는 확인하지 못했다. 반복 3개가 독립 기증자 3명이라는 뜻은 아니다.
- 논문에서 설명한 Table S1의 선별 유전자 목록은 전 유전자의 표본별 발현 행렬과 다르다. 보충 ZIP은 직접 읽지 못했고 원문의 설명만 확인했다. 따라서 보충 파일의 실제 내용 전체를 확인했다고 주장하지 않는다. [논문 원문](https://pmc.ncbi.nlm.nih.gov/articles/PMC11939387/).
- 독립 문헌인 [Park 등 2013, DOI 10.1248/bpb.b13-00101](https://www.jstage.jst.go.jp/article/bpb/36/7/36_b13-00101/_html/-char/en)은 같은 물질을 UVB로 손상한 HaCaT 각질형성세포에서 MTT로 평가했다. 세포 종류, 모델과 검사법이 다르므로 독립 피부 섬유아세포 RNA-seq 검증이 아니다. 본문의 측정법에서 처리 시간 서술이 모호하지만 그림 2 설명은 UVB 전 1시간 처리로 되어 있어, 처리 시간을 확정하지 않는다.
- [HepG2 간세포 논문](https://www.ebi.ac.uk/biostudies/europepmc/studies/S-EPMC5928089)과 GSE113247은 같은 물질이더라도 세포와 모델이 달라 대상에서 제외했다. 이 자료들로 피부 진피 섬유아세포의 독립 검증을 대체할 수 없다. [BioStudies 전체 검색](https://www.ebi.ac.uk/biostudies/studies?query=sauchinone).

## 결론과 한계

기준에 맞는 독립 발현 원자료 및 생존율 자료를 확보하지 못해 독립 발현 역전 계산과 독립 생존율 검증을 하지 못했다. 관측된 검색 범위와 직접 읽지 못한 보충 ZIP, 확인되지 않은 원자료 등록번호와 기증자 수가 한계다. 소규모 반복에서 유의한 차이가 없다는 사실은 안전성이 입증되었다는 뜻이 아니다. 어떤 결과도 사람의 치료 효과로 해석하지 않는다.

## 교훈과 후속 필요 자료

동일 논문의 여러 데이터베이스 색인을 서로 다른 독립 연구로 세지 않는다. 물질 이름만 일치한다고 세포 유형, 노화 또는 손상 모델, 처리·대조 조건과 측정법의 불일치를 무시하지 않는다. 선별 유전자 목록을 전 유전자 표본별 행렬로 취급하지 않고, 반복 수와 독립 기증자 수를 구별한다.

후속 검증에는 독립 연구 또는 기증자의 인간 피부 진피 섬유아세포에서 노화 상태와 sauchinone 처리·대조 조건을 구분할 수 있는 표본별 전 유전자 발현 원자료와 메타데이터, 원자료 등록번호, 기증자 및 생물학적 반복 정보, 대응하는 생존율 자료가 필요하다. 확보 후에만 조건을 대조하고 독립 발현 역전과 생존율을 평가한다.
