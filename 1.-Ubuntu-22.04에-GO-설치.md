1. https://go.dev/dl/ 사이트에서 Linux 파일 다운로드

2. 압축 풀고 설치 진행
```
sudo tar -C /usr/local -xzf go ~
```

3. Go 실행경로인 /usr/local/go/bin 폴더를 PATH에 추가
```
PATH=$PATH:/usr/local/go/bin
```

4. Go 버전을 간단하게 체크
```
go version
```

5. GO 실행 테스트
```
code test.go

package main
func main() {
    println("Test")
}

go run test.go
```





