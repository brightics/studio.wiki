윈도 10 [KB4598291] 업데이트를 하면 됩니다. 
(https://support.microsoft.com/en-us/topic/february-2-2021-kb4598291-os-builds-19041-789-and-19042-789-preview-6a766199-a4f1-616e-1f5c-58bdc3ca5e3b?ui=en-us&rs=en-us&ad=us).

관련:
https://github.com/numpy/numpy/issues/16744 

------------------------ 

### 윈도우 버전 확인 방법
윈도키+R => winver 
- Windows 10, 버전 2004 라고 적혀있으면 대상이다. 

![](https://user-images.githubusercontent.com/442477/91782991-adb78d00-ec39-11ea-8f44-e3e9c4ca4508.png)


*SVD, ANOVA 관련 윈도 10, 버전 2004상에서 numpy 관련 버그 패치다.*
- 참고이슈: https://github.com/numpy/numpy/issues/16744

## Brightics Python Process 중지 
전체 서비스를 Stop 하거나, Stop Python Process 버튼을 눌러서 비활성화 한다.

## 관련 패키지 다운로드 받기 
아래 5개 패키지 다운로드 한다.

- https://download.lfd.uci.edu/pythonlibs/x2tqcw5k/numpy-1.18.5+mkl-cp36-cp36m-win_amd64.whl
- https://download.lfd.uci.edu/pythonlibs/x2tqcw5k/scipy-1.5.2-cp36-cp36m-win_amd64.whl
- https://download.lfd.uci.edu/pythonlibs/x2tqcw5k/numexpr-2.7.2-cp36-cp36m-win_amd64.whl
- https://download.lfd.uci.edu/pythonlibs/x2tqcw5k/patsy-0.5.1-py2.py3-none-any.whl
- https://download.lfd.uci.edu/pythonlibs/x2tqcw5k/statsmodels-0.12.0-cp36-cp36m-win_amd64.whl

## 패치 방법

### 1. 윈도 CMD 창 열기
- 윈도키+R  
- cmd 입력후 엔터 

### 2. python 폴더로 이동
- cd c:\본인의폴더\brightics-studio\lib\python

### 3. pip 설치
- python.exe get-pip.py

### 4. Scripts 폴더로 이동
- cd Scripts

### 5. 아래 명령어로 python 라이브러리를 설치한다.
*아래 파일 위치는 다운로드 받은 위치로 변경이 필요하다.*

*또는 c:\본인의폴더\brightics-studio\lib\python\Scripts 로 파일을 복사 또는 이동시킨다.*

- pip install numpy-1.18.5+mkl-cp36-cp36m-win_amd64.whl
- pip install scipy-1.5.2-cp36-cp36m-win_amd64.whl
- pip install numexpr-2.7.2-cp36-cp36m-win_amd64.whl
- pip install patsy-0.5.1-py2.py3-none-any.whl
- pip install statsmodels-0.12.0-cp36-cp36m-win_amd64.whl