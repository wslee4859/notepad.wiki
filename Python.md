# return list.sort()가 반환되지 않는 경우 
https://minorman.tistory.com/16

### 진행률 프로세스바 

https://skillmemory.tistory.com/17

* tqdm


### 중복값 찾기

https://rfriend.tistory.com/266  

- pd.duplicated

### 필드별로 카운팅

- pd.Series.unique() 를 이용한 유일한 값 찾기 

- pd.Series.value_counts() 를 이용한 유일한 값별 개수 세기

### Column 상태에 따라 재정의 
```
dr_temp['ability_gap'] = [10 if x>=10 else x for x in dr_temp['ability_gap']]
```