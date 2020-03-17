YARN(Yet Another Resource Negotiator)은 하둡2에서 도입한 클러스터 리소스 관리 및 애플리케이션 라이프 사이클 관리를 위한 아키텍처 입니다.

## YARN 구성 
YARN은 잡트래커의 기능을 분리하여 

**자원 관리**는 `리소스 매니저`와 `노드매니저`가 담당 

**애플리케이션 라이프 사이클 관리** 기능은 `애플리케이션 마스터`와 `컨테이너`가 담당

## 등장배경(단점)
1. **병목현상**  
하둡1에서는 잡트래커가 모든 **애플리케이션의 라이프 사이클 관리**와 **클러스터의 노드 관리**를 모두 담당하여 병목 현상이 발생하였습니다.

2. **자원의 비효율적인 사용(비선점)**  
잡트래커는 클러스터의 메모리와 CPU 자원을 슬롯 단위로 리소스 관리하여 시스템의 전체 자원을 효율적으로 사용할 수 없었습니다.
   
3. **작업의 유연성 부족**  
잡 트래커의 애플리케이션은 **맵리듀스 작업만** 처리할 수 있어서 유연성이 부족하였습니다. 맵리듀스 API를 구현한 작업만 처리할 수 있었기 때문에 SQL 기반 작업의 처리나, 인메모리 기반의 작업의 처리에 어려움이 있었습니다.

## 자원관리
**클러스터 자원 관리**

* 노드 매니저
  * 클러스터의 `각 노드`마다 실행됩니다. 
  * 현재 노드의 자원 상태를 관리하고, 리소스매니저에 현재 자원 상태를 보고합니다.

* 리소스 매니저
  * 노드매니저로부터 전달받은 정보를 이용하여 클러스터 `전체`의 자원을 관리합니다. 
  * 자원 사용 상태를 모니터링하고, `애플리케이션 마스터`에서 자원을 요청하면 비어 있는 자원을 사용할 수 있도록 처리합니다.

자원을 분배하는 규칙을 설정하는 것이 스케줄러(Scheduler)입니다. 스케줄러에 설정된 규칙에 따라 자원을 효율적으로 분배합니다.

## YARN Architecture
![image](https://user-images.githubusercontent.com/45343691/76808382-fb2a7400-682a-11ea-9263-13e5f8897345.png)

## 애플리케이션 라이프사이클 관리

애플리케이션의 라이프 사이클 관리는 `애플리케이션 마스터`와 `컨테이너`를 이용하여 처리 합니다.

1. 클라이언트가 `리소스 매니저`에 애플리케이션을 제출
2. `리소스 매니저`는 비어 있는 노드에서 `애플리케이션 마스터`를 실행
3. `애플리케이션 마스터`는 작업 실행을 위한 자원을 리소스 매니저에 요청
4. 자원을 할당 받아서 각 노드에 컨테이너를 실행하고, 실제 작업을 진행 (컨테이너가 실제 작업이 실행되는 단위)
5. 컨테이너에서 작업이 종료되면 결과를 애플리케이션 마스터에게 알림
6. 애플리케이션 마스터는 모든 작업이 종료되면 리소스매니저에 알리고 자원을 해제

The application master and the MapReduce tasks run in containers that are scheduled by the resource manager, and managed by the node managers.  
![image](https://user-images.githubusercontent.com/45343691/76808972-a25bdb00-682c-11ea-81e2-74d2010559f3.png)

### 다양한 애플리케이션

YARN에서는 맵리듀스 API로 구현된 프로그램외에도 다양한 애플리케이션을 실행 할 수 있습니다.  
맵리듀스, 피그, 스톰, 스파크 등 하둡 에코시스템의 다양한 데이터 처리 기술을 이용할 수 있습니다.

![image](https://user-images.githubusercontent.com/45343691/76809094-18604200-682d-11ea-83e6-191e32dd91cd.png)

## YARN-Scheduler
**리소스 매니저**는 `클러스터 자원`을 관리하고, **애플리케이션 마스터**의 요청을 받아서 자원을 할당합니다.  
자원 할당을 위한 정책을 스케줄러라고 합니다. 하둡에서 제공하는 기본 스케줄러는 다음과 같습니다.

* 피포(FIFO) 스케줄러
* 커패시티(Capacity) 스케줄러
* 페어(Fair) 스케줄러

### FIFO Scheduler
 작업의 제출 순서대로 처리되고, 먼저 들어온 작업이 종료될 때까지 다음작업은 **대기**합니다.
 이로 인해 자원을 효율적으로 사용할 수 없기 때문에 FIFO 스케줄러는 테스트 목적으로만 사용하는 것이 좋습니다.  
![image](https://user-images.githubusercontent.com/45343691/76809753-375fd380-682f-11ea-9c5c-8c10bb8a5c25.png)

### Capacity Scheduler
* 하둡2의 **기본 스케줄러** 입니다. 트리 형태로 계층화된 큐를 선언하고 `각 큐 별로 사용가능한 자원의 용량을 할당'하여 자원을 관리합니다.  
* 예를 들어 100G의 메모리 용량을 가지는 클러스터에서 A, B 두개의 큐에 각각 40%, 60%의 용량(capacity)를 설정하면 A큐는 40G, B큐는 60G의 메모리를 사용할 수 있습니다.  
* 만약 클러스터의 자원에 여유가 있다면 설정을 이용하여 각 큐에 설정된 용량 이상의 자원을 이용하게 할 수도 있고, 운영 중에도 큐를 추가할 수 있는 유연성도 가지고 있습니다.  
![image](https://user-images.githubusercontent.com/45343691/76809762-3dee4b00-682f-11ea-96c1-50c95d55ec57.png)

### Fair Scheduler
* Fair 스케줄러는 제출 된 작업이` 동등하게 리소스를 점유`합니다.
작업 큐에 작업이 제출되면 클러스터는 자원을 조절하여 **작업에 균등하게 자원을 할당** 하여 줍니다. 
* Fair 스케줄러를 사용하면 실행 중인 모든 애플리케이션 간에 동적으로 리소스의 균형을 조정하므로 설정된 용량을 예약할 필요가 없습니다.
*  큐별로 사용가능한 용량을 할당하여 자원을 관리합니다. 예를 들어 100G의 메모리 용량을 가지는 클러스터에서 A, B 두개의 큐에 각각 최저 자원(minResource) <10000 mb, 10vcores> 최대 자원(maxResource) <60000 mb, 30vcores>을 설정하고, 각 큐가 `상황에 맞게` 최대 60G까지의 메모리를 사용하게 설정할 수 있습니다.
* 사용자 수에 관계 없이 Hadoop클러스터를 공유할 수 있는 합리적인 방법을 제공합니다.
* 각 애플리케이션이 받아야 하는 총 리소스의 비율을 결정할 때 우선 순위가 가중치로 사용되는 애플리케이션 우선 순위를 사용하여 작업할 수 있습니다.  
![image](https://user-images.githubusercontent.com/45343691/76809783-447cc280-682f-11ea-8d3d-dc29d892b05d.png)

## Capacity Scheduler 설정

yarn.scheduler.capacity(공통 접미사)

|설정값 | |
|---|---|
|maximum-applications|PRE, RUNNIG 상태로 설정 될 수 있는 최대 애플리케이션의 개수|
|maximum-am-resource-percent|애플리케이션 마스터(AM)에 할당 가능한 최대 비율. AM은 실제 작업이 돌지 않고 작업을 관리하는 역활을 하기 때문에 작업에 많은 컨테이너를 할당하기 위해 이 값을 적당히 조절해야 함|
|root.queues|root 큐에 등록하는 큐의 이름. root큐는 하위에 동록할 큐를 위해 논리적으로만 존재|
|root.[큐이름].maximum-am-resource-percent|큐에서 AM이 사용할 수 있는 자원의 비율|
|root.[큐이름].capacity|큐의 용량 비율|
|root.[큐이름].user-limit-factor|큐에 설정된 용량 * limit-factor 만큼 다른 큐의 용량을 사용할 수 있음. 클러스터의 자원을 효율적으로 사용할 수 있음. maxmimum-capacity 이상으로는 이용할 수 없음.|
|root.[큐이름].maximum-capacity|큐가 최대로 사용할 수 있는 용량|

## 큐의 계층 구조
* root
   * prod[capacity:40%, max:100%]
   * dev[capacity:60%, max:75%]
        * eng[capacity:50%]
        * science[capacity:50%]

## capacity-scheduler.xml 설정
큐별 설정값을 지정할 때는 xml의 name에 큐의 계층 형태로 설정할 큐 이름을 지정해야 합니다.
```xml
<?xml version="1.0"?>
<configuration>
  <property>
    <name>yarn.scheduler.capacity.root.queues</name>
    <value>prod,dev</value>
  </property>
  <property>
    <name>yarn.scheduler.capacity.root.dev.queues</name>
    <value>eng,science</value>
  </property>
  <property>
    <name>yarn.scheduler.capacity.root.prod.capacity</name>
    <value>40</value>
  </property>
  <property>
    <name>yarn.scheduler.capacity.root.dev.capacity</name>
    <value>60</value>
  </property>
  <property>
    <name>yarn.scheduler.capacity.root.dev.maximum-capacity</name>
    <value>75</value>
  </property>
  <property>
    <name>yarn.scheduler.capacity.root.dev.eng.capacity</name>
    <value>50</value>
  </property>
  <property>
    <name>yarn.scheduler.capacity.root.dev.science.capacity</name>
    <value>50</value>
  </property>
</configuration>
```

### 스케쥴러 설정시 주의 사항
커패시티 스케줄러를 설정할 때는 큐의 역활에 따라 용량을 잘 배분하고, 최대 사용 가능 용량(maximum-capacity)과 사용자 제한(user-limit-factor)을 이용하여 사용할 수 있는 자원의 용량을 제한해 주는 것이 중요합니다.

큐마다 사용할 수 있는 용량이 있지만 전체 클러스터에 여유가 있는경우 기본 용량에 사용자 제한을 곱한 용량(capacity * user-limit-factor) 또는 이 값이 최대 사용 가능용량을 넘어 서는 경우 최대 사용 가능용량 만큼 할당 됩니다.

`큐의 용량 = min(capacity * user-limit-factor, maximum-capacity)`

애플리케이션 마스터에 할당되는 용량 비율(yarn.scheduler.capacity.maximum-am-resource-percent)을 잘 조절해야 합니다. 제출된 작업이 많아지면서 애플리케이션 마스터가 많은 자원을 가져가면, 컨테이너를 생성할 자원이 부족해지기 때문입니다. 작업의 종류에 따라 적절한 비율을 찾는 것이 중요합니다.

## 페어 스케쥴러 설정

페어 스케줄러는 yarn-site.xml에 스케줄러 관련 설정을 하고, fair-scheduler.xml에 큐 관련 설정을 저장합니다. 10초 마다 설정파일을 읽어서 큐 설정을 갱신합니다. 

`yarn.scheduler.fair`(접미사 공통)
|설정값|기본값|비고|
|---|---|---|
|allocation.file|fair-scheduler.xml|설정파일의 이름|
|user-as-default-queue|true|큐이름을 지정하지 않았을 때 기본 큐의 사용 여부|
|preemption|false|우선순위 선점의 사용 여부|

yarn-site.xml
```xml
<property>  
 <name>yarn.resourcemanager.scheduler.class</name>  
 <value>org.apache.hadoop.yarn.server.resourcemanager.scheduler.fair.FairScheduler</value>  
</property>
```

fair-scheduler.xml
```xml
<?xml version="1.0"?>
<allocations>
    <queue name="dev">
        <minResources>10000 mb,10vcores</minResources>
        <maxResources>60000 mb,30vcores</maxResources>
        <maxRunningApps>50</maxRunningApps>
        <maxAMShare>1.0</maxAMShare>
        <weight>2.0</weight>
        <schedulingPolicy>fair</schedulingPolicy>
    </queue>

    <queue name="prd">
        <minResources>10000 mb,10vcores</minResources>
        <maxResources>60000 mb,30vcores</maxResources>
        <maxRunningApps>100</maxRunningApps>
        <maxAMShare>0.1</maxAMShare>
        <weight>2.0</weight>
        <schedulingPolicy>fair</schedulingPolicy>
        <queue name="sub_prd">
            <aclSubmitApps>charlie</aclSubmitApps>
            <minResources>5000 mb,0vcores</minResources>
        </queue>
    </queue>


  <user name="sample_user">
    <maxRunningApps>30</maxRunningApps>
  </user>
  <userMaxAppsDefault>5</userMaxAppsDefault>

    <queueMaxAMShareDefault>0.2</queueMaxAMShareDefault>

    <queuePlacementPolicy>
        <rule name="specified"/>
        <rule name="primaryGroup" create="false"/>
        <rule name="default" queue="dev"/>
    </queuePlacementPolicy>
</allocations>
```

## YARN 메모리 설정
YARN의 메모리 설정은 yarn-site.xml 파일을 수정하여 변경할 수 있습니다.  
노드매니저의 메모리, CPU 개수와 컨테이너에 할당 할 수 있는 최대, 최소 메모리등을 설정할 수 있습니다.  
기본값은 yarn-default.xml 을 참고하면 됩니다.

```xml
  <property>
   <!-- 
      1. 클러스터의 각 노드에서 컨테이너 운영에 설정할 수 있는 메모리의 총량
      2. 노드의 OS를 운영할 메모리를 제외하고 설정
      3. 노드의 메모리가 32G인경우 운영체제를 위한 4G를 제외하고 28G를 설정 
    -->
    <name>yarn.nodemanager.resource.memory-mb</name>
    <value>28672</value>
  </property>
  <property>
   <!-- 클러스터의 각 노드에서 컨테이너 운영에 설정할 수 있는 CPU의 개수 -->
    <name>yarn.nodemanager.resource.cpu-vcores</name>
    <value>8</value>
  </property>
  <property>
<!-- 하나의 컨테이너에 할당할 수 있는 메모리의 최대값, 8G가 기본값 -->
    <name>yarn.scheduler.maximum-allocation-mb</name>
    <value>8192</value>
  </property>
  <property>
<!-- 하나의 컨테이너에 할당할 수 있는 메모리의 최소값, 1G가 기본값 -->
    <name>yarn.scheduler.minimum-allocation-mb</name>
    <value>1024</value>
  </property>
  <property>
<!-- 
   1. 실제 메모리 대비 가상 메모리 사용 비율
   2. mapreduce.map.memory.mb * 설정값의 비율로 사용 가능
   3. 메모리를 1G로 설정하고, 이 값을 10으로 설정하면 가상메모리를 10G 사용 
-->
    <name>yarn.nodemanager.vmem-pmem-ratio</name>
    <value>2.1</value>
  </property>
  <property>
<!--가상 메모리에 대한 제한이 있는지 확인하여, 
    true 일 경우 메모리 사용량을 넘어서면 컨테이너를 종료 -->
    <name>yarn.nodemanager.pmem-check-enabled</name>
    <value>true</value>
  </property>
  <property>
<!-- 물리 메모리에 대한 제한이 있는지 확인하여, true 일 경우 메모리 사용량을 넘어서면 컨테이너를 종료 -->
    <name>yarn.nodemanager.vmem-check-enabled</name>
    <value>false</value>
  </property>
```