
## 사례조사

> IoT 관련 라이브러리와 프로젝트등의 리서치

### 국내

#### Thing+

<img src="https://raw.githubusercontent.com/jongkwang/IoTLabs/master/assets/img/case_research1.png">

IoT 클라우드 플랫폼을 기반으로 IoT 서비스를 구축 할 수 있도록 도와준다.

> Ref. : https://thingplus.net/

##### 특징
* IoT Device 간 연결 작업 지원 <code>(우리 프로젝트인 IoT Labs 와 같은 기능 제공)</code>
* 클라우드 기반으로 동작한다 <code>(IoT Labs 에 없는 기능)</code>
* 포털을 이용한 서비스 제공 <code>(IoT Labs 와 비슷한 기능)</code>
* API 기능 제공 <code>(IoT Labs 와 비슷한 기능)</code>

<img src="https://raw.githubusercontent.com/jongkwang/IoTLabs/master/assets/img/case_research2.png">
> Image from Thing+ (https://thingplus.net/)


##### Thing+ 의 UI 기능

* 대시보드 제공
	* 센서 데이터를 대시보드 형태로 제공
* 룰과 타임라인 제공
	* IFTTT 처럼 조건에 따른 액션(Action)을 정할 수 있음
* 차트와 통계 제공
	* 상세한 데이터는 Chart 로 분석
	* 기간별 통계 분석(Statistics)

----

#### LG CNS - IoT 플랫폼

<img src="https://raw.githubusercontent.com/jongkwang/IoTLabs/master/assets/img/case_research3.png">

LG CNS 에서 제공하는 IoT 플랫폼. <small>*아직 이름이 정해지진 않았음*</small>

> Ref. : http://blog.lgcns.com/817

##### 특징

* Gateway와 Edge Device 관련 기술 
* 대량의 데이터를 안정적으로 전달할 수 있는 통신 기술
* 이벤트 처리와 데이터 분석 및 추천을 위한 빅데이터(Big Data) 관련 기술
* 위의 언급한 기술들의 Base 제공 및 융합을 지원할 플랫폼과 Enabler 관련 기술
* 인증/권한을 통한 데이터 보안뿐만 아니라 디바이스와 칩(Chip) 레벨의 보안 기술 
* 사용자와 상호 작용할 수 있는 UI/UX 기술

<img src="https://raw.githubusercontent.com/jongkwang/IoTLabs/master/assets/img/case_research4.png">
> Image from LG CNS (http://blog.lgcns.com/817)

----

### 국외

#### AWS IoT

<img src="https://raw.githubusercontent.com/jongkwang/IoTLabs/master/assets/img/case_research_aws_iot1.png" height=100>

LG CNS 에서 제공하는 IoT 플랫폼. <small>*아직 이름이 정해지진 않았음*</small>

> Ref. : http://blog.lgcns.com/817

##### 특징

* 디바이스 연결  및 관리
	* MQTT
	* WebSockets
	* HTTP
* 디바이스 연결 및 데이터 보안
	* 모든 연결 지점에서 인증 및 엔드-투-엔드 암호화를 제공
	* 세분화된 권한이 설정된 정책을 적용
* 디바이스 데이터 처리
	* 기존의 AWS 서비스 들과 연계 가능 : AWS Lambda, Amazon Kinesis, Amazon S3, Amazon Machine Learning, Amazon DynamoDB, Amazon CloudWatch, Amazon Elasticsearch Service
* 디바이스 상태를 확인 및 설정
	* 상태를 확인하거나 설정
	* 디바이스가 언제나 온라인인 것처럼 표시

<img src="https://raw.githubusercontent.com/jongkwang/IoTLabs/master/assets/img/case_research_aws_iot2.png">

> Image from AWS (https://aws.amazon.com/ko/iot/how-it-works/)

----

#### GE (General Electric)

> 제너럴 일렉트릭은 2014년 프리딕스(Predix)라는 제조용 IoT 플랫폼을 출시
> 자사의 1조개의 관리자산에 부착된 1천만개가 넘는 센서에서 발생하는 대용량 데이터
> 분산 저장하여, 수집, 분석, 모니터링 하고 있음

<img src="https://raw.githubusercontent.com/jongkwang/IoTLabs/master/assets/img/PredixGraphic.png">
> Image from GE (http://www.ge.com/digital/predix)

* 프리딕스 프레임워크를 통해 우주/항공, 의료, 제조, 광산, 발전, 풍력 등 전 산업계에 적용 하고 있음
* 프리딕스를 클라우드 방식으로 외부에 공개

----

#### 인텔(Intel)

##### 개요

*  IT 인프라를 전방위적으로 포괄하는 형태
*  IoT와 관련하여 인텔이 제공하는 솔루션은 디바이스 및 클라우드 관리모듈인 Wind River Edge Management System
*  단말기기 컴퓨팅과 클라우드 분석의 결합을 가능하게 하는 Intel Galileo 보드/ Intel Edison 모듈/ Intel IoT Gateway 개발 키트 시리즈

<img src="https://raw.githubusercontent.com/jongkwang/IoTLabs/master/assets/img/internet-of-things-intel-iot-platform.jpg">
> Image from Intel (http://www.intel.com/content/www/us/en/internet-of-things/infographics/iot-platform-infographic.html)

##### 인텔의 IoT 플랫폼 전략

###### 디바이스 및 게이트웨이

> 물리적으로 디바이스와 클라우드 사이에 데이터의 수집, 처리 및 제어를 담당

###### 디바이스 및 클라우드 관리

> Wind River Edge Management System 을 이용하여 서비스

###### 서비스 생성 및  API

> Intel Mashery API 관리도구를 제공하여 외부 기술을 이용한 새로운 가치 창출

##### 분석 및 데이터베이스

> Intel Galileo 보드 등 여러 개발 키트를 통해 운영 효율 및 운영 인텔리전스 확보

######  보안

> 하드웨어 식별 ID, 보안부팅, 연결장치 에이전트 화이트 리스트 등 하드웨어부터 소프트웨어까지 통합된 보안 서비스 제공

#### Splunk

<img src="https://blogs.splunk.com/wp-content/uploads/2014/10/DGRM-Splunk-IoT-101.jpg">
> Image from Splunk (http://blogs.splunk.com/2014/10/22/shining-a-light-on-industrial-data)


* 빅데이터 솔류션으로 발전해 왔으나
* 최근 IoT 서비스와 접목되어 상당한 영향력을 보이고 있다
* 아키텍쳐가 간단하여 확장이 쉽고, 기 구축된 시스템의 변형을 가하지 않고 연동이 가능한 특징
 
## 결론

* 빅데이터 솔루션과 연계하여 서비스 하는 경우가 많음
* 보안이 특히 중요하며 Hardware/Software 통합 보안이 필요함
* 클라우스 서비스는 공통된 사항임
