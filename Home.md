# 웹을 지탱하는 기술 세미나 참고 문서
## 개요
이 문서는 웹 서비스를 개발할 때 필요한 기반 배경 지식과 정보, 그리고 참고 자료를 제공합니다.

## 아마존 웹 서비스(Amazon Web Service)
AWS는 구글 클라우드 플랫폼, 마이크로소프트 애저와 함께 모던 웹 서비스 개발에 많이 사용되는 클라우드 인프라 서비스([IaaS](https://github.com/cra16/overcast/wiki/IaaS))입니다.

### 왜 클라우드 인프라 서비스를 사용하나요?
전통적인 웹 서비스는 물리적으로 독립된 개별 서버를 사용해 서비스되는 형태였습니다. 서버를 운영하시 위해서 서버 하드웨어 구매 비용, 서비스가 확장됨에 따라 추가되는 비용, 그리고 관리 인력에 소요되는 비용 등 투자 대비 효율이 상당히 낮은 형태였습니다. 또한 하드웨어가 고장나거나 천지재변으로 인해 데이터가 유실되는 경우를 대비해 별도의 백업 장치가 필요했습니다. 당장 i7의 경우만 봐도 서버 하드웨어가 동아리방에 위치해 있어 꾸준한 관리를 해줘야 하는 상황입니다.

또한 새로운 서비스를 시작하려면 새로운 하드웨어를 구매해야 했고, 새로 구매한 하드웨어는 웹 서비스에 필요한 여러가지 스택을 설치해야 하는 등 초기에 많은 시간이 필요했습니다.

클라우드 인프라 서비스는 이러한 문제를 해결하기 위해 만들어졌습니다. 클라우드 인프라 서비스는 거대한 데이터 센터 안에 서버 운영에 필요한 모든 인프라와 설비를 갖추고 가상화 기술을 통해 다양한 가상 머신(인스턴스)를 불과 몇 분만에 생성해 바로 서비스에 사용할 수 있는 환경을 조성해 줌으로써 신생 IT 회사나 개인 개발자들이 서버 운영 효율 대비 비용을 과하게 지출하지 않고 마치 휴대폰 요금처럼 쓴만큼만 지불하는 종량제 모델을 만들어냈습니다.

AWS를 사용하면 미리 만들어져 있는 수 많은 시스템 이미지를 설치함으로써 예전에는 몇 시간 ~ 며칠이 걸렸던 초기 설치 작업을 몇 분으로 줄여 더 빠르게 개발을 시작할 수 있으며, 첫 12개월은 무료로 사용 가능케함으로서 많은 기능을 테스트해볼 수 있습니다.

실무자를 위한 "아마존 웹 서비스를 다루는 기술" 원고가 인터넷에 공개되어 있습니다. 이 책으로 AWS EC2 인스턴스를 생성하고 관리하는 방법을 배워보세요.
> [아마존 웹 서비스를 다루는 기술 출간 및 원고 공개](http://www.pyrasis.com/private/2014/09/30/publish-the-art-of-amazon-web-services-book)

클라우드 컴퓨팅에 대한 정보는 다음 문서를 참고해주세요.
> [Cloud Computing](https://github.com/cra16/overcast/wiki/Cloud-Computing)

## Linux
리눅스 운영체제는 오픈소스, 범용성 등의 특성 때문에 서버용 운영체제로 많이 사용됩니다. 리눅스는 오픈소스이기 때문에 여러 종류의 배포판(distro)이 존재합니다. 많이 쓰이는 서버용 배포판은 다음과 같습니다.

- [Ubuntu](http://www.ubuntu.com/)
- [CentOS](http://centos.org/)
- [Debian](https://www.debian.org/index.en.html)
- [RHEL](http://www.redhat.com/en/technologies/linux-platforms/enterprise-linux)
- [SUSE Enterprise Linux](https://www.suse.com/)

다음은 위 운영체제에 대한 구글 트렌드 비교 차트입니다.
![Google 트렌드 통계](http://i.imgur.com/NFvjkMI.png)
웹 상에서는 Ubuntu에 대한 관심이 다른 운영체제에 비해 매우 높을 것을 알 수 있습니다. 이는 즉 웹 상에서 Ubuntu에 대한 정보가 다른 리눅스보다 많다는 것을 의미합니다. CentOS도 서버용으로 쓰기에 좋은 운영체제이지만(i7이 현재 CentOS를 사용합니다), Ubuntu가 입문용으로 더 적합합니다.

### 리눅스 명령어
요즘 출시되는 리눅스 배포판은 대개 Graphical User Interface(GUI, 그래픽 사용자 인터페이스)를 가지고 출시됩니다. 그러나 개발용으로 사용하려면 결국 Command Line Interface(CLI, 명령줄 인터페이스)에서 리눅스를 다룰줄 알아야 합니다. 처음에는 적응하기 다소 어려울 수 있지만 명령어 치트 시트를 참고해서 사용하다 보면 금세 익혀서 사용할 수 있습니다.

> [Unix/Linux Command Reference](http://files.fosswire.com/2007/08/fwunixref.pdf)

또한 CLI에서 사용하는 텍스트 에디터인 vi의 치트 시트도 첨부합니다.
> [Vi/Vim 단축키 모음](https://kldp.org/files/vi-vim-cheat-sheet-ko.png)

개발자라면 리눅스는 반드시 다룰줄 알아야 합니다(마이크로소프트에 입사하지 않는 이상... 하지만 요즘은 마소에서도 리눅스에 투자 많이합니다). 복잡해 보이더라도 충분한 시간을 들여 천천히 배운다면 나중에 반드시 유용히 쓸 때가 올 것입니다.

## Stack
하나의 서비스를 완성하기 위해 여러 종류의 언어, 기술, 프레임워크, 라이브러리를 합친 형태를 Stack(스택)이라고 합니다. 보통 하나의 웹 서비스는 다음과 같은 구성을 가집니다.

- 서버의 운영체제
- Server-side 언어
  - 해당 언어의 [Framework(프레임워크)](http://jokergt.tistory.com/89)
- [Database Management System(데이터베이스 관리 시스템)](http://www.wikiwand.com/ko/%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B2%A0%EC%9D%B4%EC%8A%A4_%EA%B4%80%EB%A6%AC_%EC%8B%9C%EC%8A%A4%ED%85%9C)
- [Web Server Application](http://www.wikiwand.com/ko/%EC%9B%B9_%EC%84%9C%EB%B2%84_(%EC%86%8C%ED%94%84%ED%8A%B8%EC%9B%A8%EC%96%B4))
- [Front-end](http://www.wikiwand.com/en/Front_and_back_ends) 언어(HTML, CSS, JS)
 - 웹 사이트 디자인, 구성에 사용되는 라이브러리 또는 프레임워크

각 부분에 사용되는 언어나 프레임워크, 그리고 데이터베이스는 개발자의 취향대로 골라서 조합할 수 있습니다. 그러나 많은 개발자들의 경험을 토대로 가장 좋은 조합이 만들어졌습니다. 그리고 그러한 조합을 스택이라고 합니다. 예를 들어 PHP로 개발하는 웹 서비스는 Linux를 운영체제로, MySQL을 데이터베이스로, Apache HTTP Server를 웹 서버로 조합해 사용하는 형태가 보편적입니다. 이를 LAMP 스택이라고 합니다. 또 예를 들면, 서버사이드부터 프론트엔드까지 모든 개발을 JavaScript 언어로 하는 조합을 Javascript Full Stack이라고 합니다. 유명한 자바스크립트 풀 스택으로 [MEAN(MongoDB, Express.js, Angular.js, Node.js) 스택](http://meanjs.org/)이 있습니다. 이외에도 수 많은 종류의 스택이 존재합니다.

이러한 스택을 직접 설치해서 개발할 수도 있지만, 스택을 미리 구축한 다음 하나의 이미지로 배포하는 서비스를 사용하면 더 효율적인 개발이 될 것입니다(해당 스택을 잘 알고 있다는 가정 하에). [Bitnami](https://bitnami.com/stacks)는 바로 이런 스택을 모아서 배포하는 서비스 중 하나입니다. Bitnami에서 개발에 필요한 스택을 선택에서 운영체제에 맞는 버전을 설치하면 바로 개발을 시작할 수 있습니다. 또한 Bitnami는 스택을 운영체제에 미리 설치한 이미지를 클라우드 인프라 서비스를 통해 제공합니다. AWS에서 인스턴스를 생성할 때 Bitnami에서 제공하는 사전 정의된 시스템 이미지를 선택하고 인스턴스로 런칭해서 바로 서버를 구축할 수도 있습니다.

PHP의 경우 많이 쓰이는 XAMPP 스택을 참고하세요.
> [XAMPP](https://www.apachefriends.org/index.html)(Cross platform)

Python의 경우 Django 스택을 참고하세요.
> [Django 스택](http://www.fullstackpython.com/django.html)

> [Django Project](http://www.fullstackpython.com/django.html)

## 웹 상에서 프로그래밍을 배워봅시다
웹 상에서 프로그래밍 강의/강좌를 제공하는 사이트는 예전에도 많았습니다. 하지만 요즘에는 단순한 단방향의 강의가 아닌 인터렉티브한 학습 코스도 만들어져 서비스되고 있습니다. 웹 상에서 프로그래밍을 배울 수 있는 사이트 주소를 모아봤습니다.

### 한국어
- 생활코딩 http://opentutorials.org/course/1 웹 서비스 개발에서부터 프로젝트 관리 방법까지 포괄적인 강의를 무료로 제공합니다.
- PHP 강좌 http://phpheaven.tistory.com/12 PHP에 대한 강좌입니다.

### 영어
- https://www.codeschool.com/ 다양한 프로그래밍 언어와 프레임워크에 대한 유료 강의를 제공합니다. 주로 웹 분야의 강의가 제공됩니다. 몇몇 강의는 무료입니다.
 - https://www.codeschool.com/account/courses/try-git Git에 대한 인터렉티브 튜토리얼을 제공합니다.

## Model-View-Controller :: 웹 서비스에 사용되는 디자인 패턴

## 프론트엔드 패키지 관리자 : Bower
[Bower](http://bower.io/)는 Node.js 기반의 프론트엔드 패키지 관리 프로그램입니다. 프레임워크, 라이브러리, 에셋, 유틸 등 여러가지 기술이 모여서 하나의 웹 사이트를 구성하는데, Bower는 이러한 패키지를 설치, 업데이트, 삭제 등 관리를 한 곳에서 할 수 있게끔 설계된 프로그램입니다.

다음 링크에서 Bower에 대해 알아보세요.
> [Bower 홈페이지](http://bower.io/)
>
> [Bower : 웹 프론트엔드 패키지 관리자](http://blog.outsider.ne.kr/933)

## 많이 쓰이는 프론트엔드 프레임워크들
다음은 최근 많이 쓰이는 오픈소스 프론트엔드 프레임워크 목록입니다.