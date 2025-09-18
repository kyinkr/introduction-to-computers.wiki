Welcome to the introduction-to-computers wiki!
CPU 개요
CPU는 트렌지스라고 하는 반도체로 만들어 졌으며 메모리에 저장된 프로그램을 한 명령씩 처리합니다.

하나의 명령을 처리하는 전형적 흐름은

페치(fetch)

디코드(Decode)

실행(Execute)

저장/쓰기(Store/Write-back)

순으로 흘러가며, 모든 단계에서 내부 레지스터, 버스, 연산 장치와 제어 유닛의 신호로 아주 세밀하게 조정됩니다.

CPU란 무엇인가
CPU(중앙처리장치)는 컴퓨터의 두뇌로서, 메모리에 저장된 프로그램/명령어를 읽어와서 해석하고, ALU 레지스터를 이용해 연산을 수행하며, 이 모든 결과들을 저장하고 실행하는 장치입니다.

CPU의 요소
제어장치: 전체 흐름을 지휘(어떤 신호를 언제 보낼지 결정)

누산기(ACC): 중간 계산 결과를 담는 레지스터

ALU: 실제 산술·논리 연산 수행

프로그램 카운터, 메모리 주소/버퍼 레지스터, 명령어 레지스터: 명령어와 데이터를 가져오고, 실행할 준비를 하는 데 사용

영상을 통해 알아보는 레지스터의 종류, 제어장치와 ALU
프로그램 카운터 (Program Counter) - 다음에 수행 할 메모리의 주소를 넣음

메모리 주소 - 프로그램 카운터에서 수행할 주소를 넘겨 받은 다음에 그 주소를 찾아가 데이터를 가져오는 역할

메모리 버퍼 - 메모리 주소 레지스터가 가져온 데이터나 명령들을 일시적으로 저장

저장된 내용 중 명령은 명령어 레지스터로 전송

연산에 사용될 데이터는 누산기 레지스터로 이동

명령어 - 명령어에 관한 데이터가 저장

누산기 - 연산의 결과 값이나 중간 값을 일시적으로 저장

최종 결과는 메모리 버퍼 레지스터를 통해 메모리로 전
제어장치 - 명령어 레지스터에 있는 명령어를 받아 해석하고 해석된 명령을 실행할 시스템에 지시를 보내줌

ALU - 산술 논리 연산을 실행

Fetch (명령어 가져오기)
프로그램 카운터(PC): 현재 실행할 명령어의 주소를 가리킴.
MAR (메모리 주소 레지스터): 현재 PC 값을 MAR로 옮겨 주소버스에 전달
제어장치가 메모리 읽기(Read) 신호를 보냄
메모리 값이 MBR (메모리 버퍼 레지스터)로 들어옴
IR (명령어 레지스터)애 저장
PC 자동 증가
Decode (명령어 해석)
제어장치가 IR의 명령어 비트를 해독
제어장치는 이후 동작에 필요한 제어 신호(메모리 읽기, ALU 입력 경로 등)를 준비
Execute (실행)
제어장치가 다시 메모리 읽기 신호를 보냄
메모리 주소에 저장된 값아 MBR로 들어옴
이 값을 누산기(ACC, Accumulator)로 로드
Store/Write-back (결과 저장)
LOAD 명령은 메모리 → 누산기 복사이므로 결과가 이미 저장됨
다음 PC가 가리키는 주소로 명령해 다음 주소로 넘어감
고급 프로그래밍 언어 코딩, 어셈블리 언어, 기계어
고급 프로그래밍 언어로 만들어진 코드가 컴파일 과정을 거치게 되면서 어셈블리어로 바뀌게 된다. 이 어셈블리어는 약속된 규칙에 따라 기계어로 바뀌게 된다.

CPU에서 정보가 어떻게 처리되는지 영상을 통한 예시
LOAD[10]
프로그램 카운터 레지스터에 가져와야 할 메모리의 주소가 있음
image
위의 주소는 메모리 주소 레지스터로 전달
image
메모리 주소 레지스터는 100번지에 있는 데이터를 가져와 메모리 버퍼 레지스터에 저장
image
1-3번까지 메모리의 데이터를 CPU로 가져오는 과정을 인출이라고 한다
메모리 버퍼 레지스터에 있는 **LOAD[10]**이란 정보는 10번지에서 있는 데이터를 가져오라는 명령이기에 명령어 레지스터로 옯겨짐
이 다음 프로그램 카운터에 2가 더해지는데 이 이유는 아래 사진에서 보여지듯 다음에 수행할 메모리는 전에 주소보다 두 칸이 아래 있기 때문임
명령어 레지스터에 저장된 명령은 제어장치로 이동되어 해석 (해석 단계)
이 명령을 통해 메모리 주소에 10이 입력되고 10번지의 데이터를 읽어와서 메모리 버퍼 레지스터에 저장됨
image
ADD[11]
10번지에 저장된 값은 명령어가 아닌 데이터기 때문에 누산기 레지스터에 저장
이렇게 한 줄을 마친 다음에 다음 줄을 처리하기 위해 프로그램 카운터에 저장된 주소를 가져옴
메모리 주소 레지스터에 다음 주소가 들어옴
이 주소에 있는 정보가 메모리 버퍼 레지스터에 들어옴
이는 11번지 주소 값을 더하라는 명령이기 때문에 명령어 레지스터로 옮겨짐
프로그램 카운터에 다시 2가 더해지고 명령어는 제어장치로 이동되어 해석
더하기 명령을 실행하기 위해서 누산기 레지스터에 저장된 데이터는 산술 논리장치(ALU)로 전달
위 스텝과 같이 다음 11번지의 주소가 메모리 주소 레지스터에 입력됨
11번지에 있는 데이터를 메모리 버퍼 레지스터에 저장
이 값은 누산기 레지스터로 입력되고, 산술 논리장치에서 처리되어 결과 값은 다시 누산기 레지스터에 저장됨
image * 산술 논리장치에서 계산되는 과정을 실행 단계라고 합니다.
STORE[12] 마지막 명령을 처리하기 위해서 다시 프로그램 카운터에 있는 주소를 읽어와 위 단계와 동일하게 해준다.
마지막으로 누산기 레지스터에 저장 된 값을 메모리 버퍼 레지스터를 통해 12번지 메모리에 저장하면 프로그램이 완성된다.
image
즉 CPU는 데이터를 인출하고, 해석하고, 실행한 다음 저장하는 과정을 거친다.

내용 출처 : https://www.youtube.com/watch?v=Fg00LN30Ezg

Pages 2
Find a page…
[Home](https://github.com/jhlee710/---CPU-/wiki)
[컴퓨터개론 ‐ CPU가 프로그램을 실행하는 과정](https://github.com/jhlee710/---CPU-/wiki/%EC%BB%B4%ED%93%A8%ED%84%B0%EA%B0%9C%EB%A1%A0-%E2%80%90-CPU%EA%B0%80-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%A8%EC%9D%84-%EC%8B%A4%ED%96%89%ED%95%98%EB%8A%94-%EA%B3%BC%EC%A0%95)
[CPU 개요](https://github.com/jhlee710/---CPU-/wiki/%EC%BB%B4%ED%93%A8%ED%84%B0%EA%B0%9C%EB%A1%A0-%E2%80%90-CPU%EA%B0%80-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%A8%EC%9D%84-%EC%8B%A4%ED%96%89%ED%95%98%EB%8A%94-%EA%B3%BC%EC%A0%95#cpu-%EA%B0%9C%EC%9A%94)
[CPU란 무엇인가](https://github.com/jhlee710/---CPU-/wiki/%EC%BB%B4%ED%93%A8%ED%84%B0%EA%B0%9C%EB%A1%A0-%E2%80%90-CPU%EA%B0%80-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%A8%EC%9D%84-%EC%8B%A4%ED%96%89%ED%95%98%EB%8A%94-%EA%B3%BC%EC%A0%95#cpu%EB%9E%80-%EB%AC%B4%EC%97%87%EC%9D%B8%EA%B0%80)
[CPU의 요소](https://github.com/jhlee710/---CPU-/wiki/%EC%BB%B4%ED%93%A8%ED%84%B0%EA%B0%9C%EB%A1%A0-%E2%80%90-CPU%EA%B0%80-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%A8%EC%9D%84-%EC%8B%A4%ED%96%89%ED%95%98%EB%8A%94-%EA%B3%BC%EC%A0%95#cpu%EC%9D%98-%EC%9A%94%EC%86%8C)
[영상을 통해 알아보는 레지스터의 종류, 제어장치와 ALU](https://github.com/jhlee710/---CPU-/wiki/%EC%BB%B4%ED%93%A8%ED%84%B0%EA%B0%9C%EB%A1%A0-%E2%80%90-CPU%EA%B0%80-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%A8%EC%9D%84-%EC%8B%A4%ED%96%89%ED%95%98%EB%8A%94-%EA%B3%BC%EC%A0%95#%EC%98%81%EC%83%81%EC%9D%84-%ED%86%B5%ED%95%B4-%EC%95%8C%EC%95%84%EB%B3%B4%EB%8A%94-%EB%A0%88%EC%A7%80%EC%8A%A4%ED%84%B0%EC%9D%98-%EC%A2%85%EB%A5%98-%EC%A0%9C%EC%96%B4%EC%9E%A5%EC%B9%98%EC%99%80-alu)
[Fetch (명령어 가져오기)](https://github.com/jhlee710/---CPU-/wiki/%EC%BB%B4%ED%93%A8%ED%84%B0%EA%B0%9C%EB%A1%A0-%E2%80%90-CPU%EA%B0%80-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%A8%EC%9D%84-%EC%8B%A4%ED%96%89%ED%95%98%EB%8A%94-%EA%B3%BC%EC%A0%95#fetch-%EB%AA%85%EB%A0%B9%EC%96%B4-%EA%B0%80%EC%A0%B8%EC%98%A4%EA%B8%B0)
[Decode (명령어 해석)](https://github.com/jhlee710/---CPU-/wiki/%EC%BB%B4%ED%93%A8%ED%84%B0%EA%B0%9C%EB%A1%A0-%E2%80%90-CPU%EA%B0%80-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%A8%EC%9D%84-%EC%8B%A4%ED%96%89%ED%95%98%EB%8A%94-%EA%B3%BC%EC%A0%95#decode-%EB%AA%85%EB%A0%B9%EC%96%B4-%ED%95%B4%EC%84%9D)
[Execute (실행)](https://github.com/jhlee710/---CPU-/wiki/%EC%BB%B4%ED%93%A8%ED%84%B0%EA%B0%9C%EB%A1%A0-%E2%80%90-CPU%EA%B0%80-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%A8%EC%9D%84-%EC%8B%A4%ED%96%89%ED%95%98%EB%8A%94-%EA%B3%BC%EC%A0%95#execute-%EC%8B%A4%ED%96%89)
[Store/Write-back (결과 저장)](https://github.com/jhlee710/---CPU-/wiki/%EC%BB%B4%ED%93%A8%ED%84%B0%EA%B0%9C%EB%A1%A0-%E2%80%90-CPU%EA%B0%80-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%A8%EC%9D%84-%EC%8B%A4%ED%96%89%ED%95%98%EB%8A%94-%EA%B3%BC%EC%A0%95#storewrite-back-%EA%B2%B0%EA%B3%BC-%EC%A0%80%EC%9E%A5)
[고급 프로그래밍 언어 코딩, 어셈블리 언어, 기계어](https://github.com/jhlee710/---CPU-/wiki/%EC%BB%B4%ED%93%A8%ED%84%B0%EA%B0%9C%EB%A1%A0-%E2%80%90-CPU%EA%B0%80-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%A8%EC%9D%84-%EC%8B%A4%ED%96%89%ED%95%98%EB%8A%94-%EA%B3%BC%EC%A0%95#%EA%B3%A0%EA%B8%89-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%98%EB%B0%8D-%EC%96%B8%EC%96%B4-%EC%BD%94%EB%94%A9-%EC%96%B4%EC%85%88%EB%B8%94%EB%A6%AC-%EC%96%B8%EC%96%B4-%EA%B8%B0%EA%B3%84%EC%96%B4)
[CPU에서 정보가 어떻게 처리되는지 영상을 통한 예시](https://github.com/jhlee710/---CPU-/wiki/%EC%BB%B4%ED%93%A8%ED%84%B0%EA%B0%9C%EB%A1%A0-%E2%80%90-CPU%EA%B0%80-%ED%94%84%EB%A1%9C%EA%B7%B8%EB%9E%A8%EC%9D%84-%EC%8B%A4%ED%96%89%ED%95%98%EB%8A%94-%EA%B3%BC%EC%A0%95#cpu%EC%97%90%EC%84%9C-%EC%A0%95%EB%B3%B4%EA%B0%80-%EC%96%B4%EB%96%BB%EA%B2%8C-%EC%B2%98%EB%A6%AC%EB%90%98%EB%8A%94%EC%A7%80-%EC%98%81%EC%83%81%EC%9D%84-%ED%86%B5%ED%95%9C-%EC%98%88%EC%8B%9C)
Clone this wiki locally
https://github.com/jhlee710/---CPU-.wiki.git
Footer
© 2025 GitHub, Inc.
Footer navigation
[Terms](https://docs.github.com/site-policy/github-terms/github-terms-of-service)
[Privacy](https://docs.github.com/site-policy/privacy-policies/github-privacy-statement)
[Security](https://github.com/security)
[Status](https://www.githubstatus.com/)
[Community](https://github.community/)
[Docs](https://docs.github.com/)
[Contact](https://support.github.com/?tags=dotcom-footer)
Manage cookies