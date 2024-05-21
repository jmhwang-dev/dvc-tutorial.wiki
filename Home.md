Welcome to the dvc-tutorial wiki!

# DVC 특징
- 대부분의 스토리지와 호환
- git 호스팅 서버와 연동
- 데이터 파이프라인을 DAG으로 관리
- git과 유사한 인터페이스

# 명령어
## 초기 설정
```shell
git init
dvc init
echo hello > data.txt
dvc add data.txt
```

```shell
git add .
git commit -m "first data"
```

## (원격) 스토리지 설정
```shell
mkdir -p /tmp/dvcstore
dvc remote add -d myremote /tmp/dvcstore
dvc push # /tmp/dvcstore에 데이터 생성 확인
```

## (원격) 스토리지에서 데이터 다운로드 확인
```shell
rm -rf .dvc/cache
dvc pull
```

## 데이터 내용 수정
```shell
# dvc data status로 데이터 변경점 없음 확인 가능
cat data.txt # hello!
echo hello dvc! > data.txt
cat data.txt # hello dvc!

dvc data status # 변경 확인
dvc add data.txt.dvc

git commit -am "update data"
```

## 이전 버전 데이터로 되돌리기
```shell
git checkout [이전커밋] data.txt.dvc
dvc checkout
cat data.txt # hello dvc!
```