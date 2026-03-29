# AI 이미지 학습 

## 포켓몬 이미지 학습
불, 풀, 물 타입 포켓몬의 이미지를 타입당 각 15장씩 학습 후 테스트

### 테스트 결과
<img width="1262" height="890" alt="1" src="https://github.com/user-attachments/assets/ad3cf02a-360b-4bb0-b915-f3c6c17d928a" />
<img width="1326" height="911" alt="11" src="https://github.com/user-attachments/assets/9c28f6c2-f3d4-45f7-b2a8-dda1576a0b5a" />
<img width="1356" height="921" alt="111" src="https://github.com/user-attachments/assets/be2c76a4-24e8-4b24-b700-269d9dbbf40a" />

불, 물, 풀 타입의 다른 포켓몬을 넣었을 때, 잘 인식하고 있는 것이 확인됨.
색패턴 학습으로 인식한 것으로 생각됨.

## 과일 이미지 학습
사과, 바나나, 오렌지 이미지를 각 과일당 15장씩 학습 후 테스트

### 테스트 결과

<img width="1364" height="886" alt="2" src="https://github.com/user-attachments/assets/5856ebfc-94bf-4a94-ac47-ad2099d851a9" />
<img width="1295" height="891" alt="3" src="https://github.com/user-attachments/assets/43bdf44e-d180-4f01-b485-928cf45c6330" />

귤과 레몬 전부 오렌지로 인식. 색은 바나나와 같으나, 모양패턴을 인식하여 오렌지로 인식한 것으로 생각됨.

#### 오류 

<img width="1293" height="891" alt="오류 1" src="https://github.com/user-attachments/assets/f05768f3-7285-41cf-988a-820efbbb623b" />

노란색 배경과 사과에 다른물체가 감겨있는 이미지로 테스트. 
배경색의 노란색을 인식했고, 사과의 외관에 형태 변형있어, 가장 유사한 바나나로 인식것 같음.

#### 오류해결

<img width="1287" height="891" alt="오류해결" src="https://github.com/user-attachments/assets/da289d9c-d6e9-4cc0-9f8b-af1008334fd4" />

테스트 이미지와 유사한 사과이미지를 추가해 다시 학습시키고, 테스트.

#### **결과 : 해결**

노란색 배경의 사과 이미지와 사과의 일부분이 가려진 사과이미지를 추가한 후 사과로 잘 인식됨.
이미지 추가 학습 후 정확도가 높아진 것을 확인.

## 결과 

### 포켓몬 타입 인식 AI 모델

포켓몬의 불, 물, 풀 타입의 이미지를 각 15장씩 학습시키고 테스트
인식 잘됨. 정확도 높음.

테스트 이미지의 색 패턴을 분석하여 각 타입을 알아냄.

### 과일 이미지 인식 AI 모델

사과, 바나나, 오렌지의 이미지를 각 15장씩 학습시키고 귤과 레몬으로 인식 테스트
귤과 레몬 전부 색은 바나나와 같은 노란색이지만, 형태가 오렌지와 유사해 귤과 레몬 이미지를 오렌지로 인식.

### 인식 오류

배경이 노란색이고 사과의 일부분이 가려진 이미지를 테스트함.
배경색과 형태를 잘못 인식. 테스트이미지를 바나나로 인식함.

### 오류해결

배경이 노란색인 사과 이미지와 외곽형태가 가려진 사과의 이미지를 추가 후 재학습.
추가학습 후 테스트 결과 사과로 인식함.
유사한 이미지의 추가로 인식인 잘되는 것을 확인함.






