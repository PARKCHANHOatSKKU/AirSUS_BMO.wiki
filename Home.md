Welcome to the AirSUS_BMO wiki!

## Members

* 박찬호
* 유동연
* 이수지
* 김영갑

## 리눅스 포팅 ()

지금(2016-01-30)까지의 ROS2.0의 공식지원 운영체제는 Ubuntu 14.04(64bit)가 유일하다. 따라서 ROS2.0 개발자들과 동일한 환경에서의 실험을 위해 오드로이드에 Ubuntu 14.04를 포팅한다. 포팅하는 과정은 [오드로이드 위키](http://odroid.com/dokuwiki/doku.php?id=en:odroid_flashing_tools)를 기반으로 작성하였다.

우선 우분투 이미지를 다운받자. Odroid-XU는 단종된 상품으로 이미지 업데이트가 중단된 실정이다. 오드로이드의 우분투 이미지 [저장소](http://odroid.in/ubuntu_14.04lts/)에서 가장 최신 이미지와 md5sum을 다운받는다. 다운로드가 완료되면 파일에 문제가 없는지 확인하기 위하여 파일 체크섬 검사를 한다.

```
$ md5sum -c ubuntu-14.04lts-xubuntu-odroid-xu-20140714.img.xz.md5sum
ubuntu-14.04lts-xubuntu-odroid-xu-20140714.img.xz: OK
```

체크섬 파일 생성이 귀찮다면 생성되는 체크섬과 직접 비교하여도 된다.

```
$ md5sum ubuntu-14.04lts-xubuntu-odroid-xu-20140714.img.xz
be8b85dc7eda6170c8e37191779f96b1  ubuntu-14.04lts-xubuntu-odroid-xu-20140714.img.xz
```

체크섬 결과 이상이 없다면 압축된 파일을 추출하도록 한다. tar 유틸리티는 추출하는 도중 dirty chunk를 생성하는 일이 잦으므로 unxz 유틸리티를 사용하도록 한다.

```
$ unxz ubuntu-14.04lts-xubuntu-odroid-xu-20140714.img.xz
```

sd/emmc 카드를 PC에 연결 후 추출된 우분투 이미지를 올리도록 한다. 대부분의 배포판에 이미 설치되어 있는 dd(Disk Destroyer) 유틸리티를 사용하도록 한다. dd는 경로를 잘못 지정하면 매우 위험한 결과를 초래하는 유틸리티로 신중히 인자들을 작성해주어야 한다. 특히 of 인자를 작성할 때, /dev/sdb 와 같은 경로명보다 /dev/disk/by-id/... 형식의 경로를 입력하는 것을 추천한다. 이 경로는 실수로 PC를 망치는 일을 방지할 수 있다. /dev/disk/by-id/ 디렉토리에 ...p1, ...p2 와 같이 파티션이 여러개 있을 경우, 파티션이 아닌(p가 없는) 최상위 디스크 경로를 입력한다. 꽤 오랜시간이 소요되니 성급히 ctrl+c를 입력하는 만행을 저지르지 말자. 기록이 완료되었다는 메세지를 보면 sync 명령어를 통해 캐시데이터를 비워준다.

```
$ sudo dd if=<my/odroid/image.img> of=</dev/path/of/card> bs=1M conv=fsync
$ sync
```

sd/emmc 카드를 오드로이드 보드에 연결 후 부팅을 한다. 본인의 카드에 맞춰 boot ROM code가 boot media를 찾을 수 있도록 boot config PIN을 설정해준다. 부팅이 완료되면 현재 사용가능한 저장공간을 살펴보자. 아마도 sd/emmc 카드에 비해 매우 작은 공간이 주어져 있을 것이다. 이런 경우 파티셔닝을 다시 해주어야 한다. 파티셔닝은 오드로이드에서 파티션이 마운트된 상태로 진행한다.

```
$ sudo fdisk /dev/mmcblk0
Command (m for help): p
(/dev/mmcblk0p2의 시작 블록을 기억해둔다, e.g. 208896)
Command (m for help): d
Partition number: 2
Command (m for help): n
~~, ~~, primary: p
partition number: 2
Starting block: 208896
End block: (엔터 입력. 엔터키를 입력하면 default값으로 사용가능한 공간의 끝을 지정하게 된다.)
Command (m for help): w
```

아마 몇몇 경고와 함께 프로그램이 끝났을 것이다. 아직 새로운 파티셔닝 정보가 반영되지 않은 상태이니 오드로이드를 재부팅 하도록 한다. 재부팅 후 변경된 파티셔닝 정보를 반영한다. 반영 후 새로운 파티셔닝 정보가 반영된 것을 확인할 수 있을 것이다.

```
$ sudo resize2fs /dev/mmcblk0p2
```

## Installation

1. ODROID Utility 를 실행시켜 가능한 모든 업데이트 수행
2. 파이썬 설치  
   -a     http://www.python.org/download  에 접속  
   -b     Python 최신 버전 다운로드  
   -c     Download 디렉토리로 이동  
   -d     압축 해제   
```
$ xz -d Python-3.5.1.tar.xz 
$ tar -xvf Python-3.5.1.tar
```  
   -e     해당 디렉토리로 이동하여 configure 실행  
```
$ ./configure
```  
   -f      파이썬 소스를 컴파일 
```
$ make
```  
   -g     인스톨  
 ```
$ sudo make install
```  

See [[the installation page|Installation]].