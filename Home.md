## 1.식판, 손, 숫가락, 젓가락 모델

경로: military_yolact/yolact_plate/yolact_pngFile_plate.py

기능 및 변경사항: 식판, 손, 숫가락, 젓가락만을 분할(segmentation)

## 2. 음식 모델(식판, 손, 숫가락, 젓가락 제외)

경로: military_yolact/yolact_predict/yolact_pngFile_predict.py

주요기능: 식판, 손, 숫가락, 젓가락 제외한 음식들을 분할(segmentation)

## 3. 부피 계산 모델 (군대용)

>경로: military_yolact/calcVolume_m_yolact.py

> 주요기능:

foodLocation : 음식이 몇번째 반찬통에 있는지 찾아내는 함수

makeEachFoodVolume : 각 음식이 식판의 어느 위치(국, 밥, 반찬통1,2,3)에 있는지 출력해줌 (location_dict)

## 4. json 변환 파일1 (일반용)

> 경로: military_yolact/json_conversion.py

> 주요기능:

* onlyPlateJson, onlyPlate: 폴더 내 json에서 tray 라벨만 남기기

* onlyPHCSJson, onlyPHCS: 폴더 내 json에서 tray, hand, chopsticks, spoon 라벨만 남기기

* delTHSCJson, delTHSC: 폴더 내 json 파일에서 tray, hand, spoon, chopsticks 제거 

* png, json 쌍이 있는 파일들만 선별

* 음식 모델을 위한 데이터 전처리 - 한 카테고리에 속한 음식들을 같은 라벨로 변경

* Train, Validation Split

## 5. json 변환 파일2 (음식카운트용)

> 경로: military_yolact/utils/json_conversion_foodcount.py

> 주요기능:

* foodExtract, foodListExtract: 폴더 내 json파일들로부터 모든 음식 리스트 가져오기 

* foodCountExtract: 폴더 내 json파일들로부터 음식별 갯수 가져오기 



## 6. 모델의 음식별 검출률 측정

>경로: military_yolact/utils/DetectionRate.py

>주요기능: 

* Input: 모델 경로, 학습 데이터셋의 경로, validation 데이터셋의 경로

* Output: ./DetectionRate.csv

* DetectionRate.csv의 예)
	food	data_num/class_elems_num	pngCount	error count	wrong label	Detection Rate
0	kongnamulguk	129.1	20	20	{'kongnamulgimchiguk': 8, 'dwaejigogiganjang': 4, 'mapadubu': 1, 'mumiyeokchomuchim': 1, 'nakjijeos': 1}	0.0
1	jeyukbokkeum	180.5	18	4	{'kongnamulgimchiguk': 1}	0.7777777777777778

data_num/class_elems_num : 데이터의 갯수/카테고리 내 클래스 갯수

pngCount: target이 포함된 이미지의 갯수 (dafault: 최대 20개)

error count: 잘못 찾은 라벨들의 갯수

wrong label: 잘못 찾은 라벨들의 갯수

DetectionRate: 라벨을 올바르게 찾을 확률

## 7. 사진 합성

> 경로: military_yolact/utils/composition/composition.py

> 주요기능:

* Input: 음식이 포함된 사진, 추출할 음식의 라벨, 합성할 사진

* Output: 합성된 사진 png, json파일이 composition 폴더에 저장

## 8. Train/Validation Split

> 경로: military_yolact/utils/Train_Validation_Split.py

> 주요기능: 일자, BLD별로 일정한 비율로 validation set을 추출

* Input: training set 경로, validation set의 비율

* Output: valid폴더로 일부 파일이 이동 

## 기타: augment_trainSet_png.py (Augmentation을 위한 파일)




# README.md
여러분들이 저장소에 리포지토리를 추가하면 아래와 같은 README.md 파일이 생성되는 것을 볼수 있습니다!
이 파일에는 프로그램에 대한 설명 및 개발과정 등을 작성해 어떤 프로젝트인지 한눈에 알수 있게 하는것이 좋습니다.
그렇다면 이 파일은 어떻게 작성해야 하는 걸까요?
## 마크다운 언어 문법
README.md파일의 확장자를 보면 md 즉 markdown으로 된 파일임을 알수 있습니다. 그렇다면 markdown 문서를 작성하려면 어떻게 해야할까요?
>깃허브의 README.md는 markdown 및 HTML을 지원합니다!  
>작성할때 한글과 같이 아래 마크다운 문법을 지키면서 작성하시면 됩니다~
## 0.다음줄로 넘기기
> 마크다운은 다음줄로 넘기려면 문장의 끝에 스페이스바를 두번누르던지 엔터를 두번눌러야지 다음줄로 넘어갑니다.
## 1.글자 크기
>글자크기는 # 을 이용하여 정
***
할수 있으며 아래와 같이 #의 개수에 따라 크기가 달라집니다.
>글자크기는 # 을 이용하여 정할수 있으며 아래와 같이 #의 개수에 따라 크기가 달라집니다.
* # 안녕하세요
  >\# 안녕하세요
* ## 안녕하세요
  >\#\# 안녕하세요
* ### 안녕하세요
  >\#\#\# 안녕하세요
* #### 안녕하세요
  >\#\#\#\# 안녕하세요
* ##### 안녕하세요
  >\#\#\#\#\# 안녕하세요
* ###### 안녕하세요
  >\#\#\#\#\#\# 안녕하세요
## 2.강조하기
>강조는 **을 강조하고 싶은 부분의 양쪽을 감싸주면 됩니다.
* 나는 **배**가고프다
  >나는 \*\*배\*\*가고프다
## 3.기울임체
>기울임체는 ***을 기울이고 싶은 부분의 양쪽을 감싸주면 됩니다.
* 나는 ***배가고프다***
  >나는 \*\*\*배가고프다\*\*\*
## 4.취소선
>취소선은 ~~을 취소선을 넣고싶은 부분의 양쪾을 감싸주면 됩니다.
* 으아아아ㅏ ~~과제~~ 하기 귀찮다
  >으아아아ㅏ \~\~과제\~\~ 하기 귀찮다
## 5.코드 넣기
>코드 넣기 기능은 \`\`\`언어 \`\`\`로 감싸주면 되고 자동 하이라이트를 지원합니다.
```c
#include<stdio.h>
int main(void)
{
    printf("Hello Interface!\n");
    return 0;
}
```
>\```c  
>#include<stdio.h>  
>int main(void)  
>{  
>    printf("Hello Interface!\n");  
>    return 0;  
>}  
>\```
## 6.인용
>인용을 하려면 문장 앞에 \>를 붙이면 됩니다.  
* >이것은 인용이다  

  >\>이것은 인용이다

## 7.URL 링크
* >url이 들어나는 링크 방법  
https://help.github.com/categories/writing-on-github/
* >url이 들어나지 않게 링크 하는 방법  
[바로가기](https://help.github.com/categories/writing-on-github/)  
\[바로가기](https://help.github.com/categories/writing-on-github/)
## 기타 다른 기능
>이모티콘을 출력하는 Emoji, URL링크, 이미지 등은 아래의 github 공식 사이트에서 확인할수 있습니다
>https://help.github.com/categories/writing-on-github/


## 8.출처
<https://github.com/sejong-interface/Interface_Manual/wiki/Git-%EC%8B%9C%EC%9E%91%ED%95%98%EA%B8%B0%233-README.md-%ED%8C%8C%EC%9D%BC-%EC%9E%91%EC%84%B1%ED%95%98%EA%B8%B0%21/_edit>
