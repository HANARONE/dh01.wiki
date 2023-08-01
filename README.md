# 프로젝트명
신용평가등급 모델을 통한 디지털 점포 전략

## 프로젝트 정의
신용 관련 정보를 기반으로 금융회사 소비자에 대한 신용점수 분류 수행
및 소비자 특성을 파악하여 디지털 점포 타겟 대상 선정
(우리의 가정 : 보유한 대출의 개수, 신용정보 조회 횟수, 계좌의 수가 많은 사람이 금융 접근성이 높기 때문에 주요 영업 대상이 될 수 있음. => 근거가 될 레퍼런스 필요)


## 도출 배경
<디지텉 점포의 필요성>

미국 인터넷 은행 ‘모벤’의 창업자이자 ‘뱅크 4.0’의 저자인 브렛 킹은 핀테크가 플랫폼 경쟁력을 내세워 전례 없는 속도로 고객 기반을 넓히며 전통 은행을 위협하고 있다면서 기존 은행이 살아남으려면 혁신 기술을 적극 받아들여야 한다고 강조했다. 미국 은행 계정의 약 66%가 온라인화된 상황에서 디지털을 수용하지 못한 은행들 역시 순차적으로 통폐합, 파산하게 될 것이라고 전했다. 향후 30년 후에는 AI가 모든 업무를 수행하더라도 그 과정에는 오프라인 점포가 디지털 점포로 전환되는 기간이 필요할 것으로 보인다. 
[참고 링크](https://www.donga.com/news/Economy/article/all/20230601/119569784/1)


미국 은행의 매출 대비 인력 등 운영 비용은 아시아 은행에 비해 월등히 높은 편이다. 이에 은행들은 효율성 제고를 위해 오프라인 점포를 통폐합하고 디지털 뱅킹을 확대하고 있다. 디지털 점포를 도입하면 오프라인 점포 대비 인건비, 임대료 줄임으로써 평균 거래 비용을 40배 이상 낮출 수 있다. 
[참고 링크](https://dbr.donga.com/article/view/1202/article_no/10184)

## Data Description

- ID (ID)
- Customer_ID   (고객 별 ID)
- Month (해당 월)
- Name (성함)
- Age (연령)
- SSN (사회보장번호)
- Occupation   (직업)
- Annual_Income   (연 수입)
- Monthly_Inhand_Salary   (월 실수령 급여)
- Num_Bank_Accounts   (계좌 수)
- Num_Credit_Card   (신용카드 갯수)
- Interest_Rate   (이자율)
- Num_of_Loan   (대출 갯수)
- Type_of_Loan   (대출 종류)
- Delay_from_due_date   (평균 연체일)
- Num_of_Delayed_Payment   (평균 연체 횟수)
- Changed_Credit_Limit   (신용 한도 변화율)
- Num_Credit_Inquiries   (신용조회횟수)
- Credit_Mix   (신용유형다양화)
- Outstanding_Debt   (미상환잔액)
- Credit_Utilization_Ratio   (신용카드 이용률)
- Credit_History_Age   (신용거래기간 )
- Payment_of_Min_Amount   (월 할부금 상환 여부)
- Total_EMI_per_month   (월별 상환금액)
- Amount_invested_monthly   (월 투자액)
- Payment_Behaviour   (지불행동)
- Monthly_Balance   (월잔액)
- Credit_Score   (신용등급)



</body>

</html>

