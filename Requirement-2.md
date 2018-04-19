# Required Packages for LM building
제로스 프로젝트에서는 [한국어 표준 발음](https://www.korean.go.kr/front/page/pageView.do?page_id=P000097&mn_id=95)에
근거하여 주어진 단어/형태소 에 대해 발음열(pronunciation sequence)을 생성합니다.
한국어 표준발음 법 자체가 형태소 정보에 대한 확인이 필요한 부분이 있는 관계로
발음열 생성을 위한 프로세스에서 konlpy 내의 mecab 기능을 활용합니다.

## 1. Package list to be installed
* [konlpy](http://konlpy.org/en/v0.4.4/)
* [mecab](http://konlpy.org/en/v0.4.4/api/konlpy.tag/#mecab-class)

## 2. Package installation
```
sudo apt-get install parallel
sudo add-apt-repository ppa:openjdk-r/ppa 
sudo apt-get update
sudo apt-get install g++ openjdk-7-jdk python-dev python3-dev
sudo python3 -m pip install JPype1-py3
sudo python3 -m pip install konlpy
sudo apt-get install curl
sudo -s
bash <(curl -s https://raw.githubusercontent.com/konlpy/konlpy/master/scripts/mecab.sh)
```