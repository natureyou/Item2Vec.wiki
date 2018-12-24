product recommendation with Item2Vec

- S3에 있는 View Log와 Order Log Data 활용
- Word2Vec 방식으로 각 Item을 Vector Space에 Embedding
- Item들간 Similarity 계산하여 연관 상품 추천


[Code Structure]
  1. Log Parsing (From S3)
  2. Dataset Building
  3. Training
  4. Testing / Result
  5. Uploading (To S3)
  

# Follow-Up Work
- Embeded item vector를 활용해 LSTM 적용 : 시계열 추천 > 개인화 추천 적용 가능
- Item Category, Item Name, Item Image 등의 Meta Data 추가 활용하여 Embedding
- User2Vec을 활용하여 User Clustering
