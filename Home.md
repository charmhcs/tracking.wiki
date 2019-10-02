
1. 프레임워크 구성도
1.1 개요
1.2 상세 구성 설명 
저장소
MongoDB 3.4.16
MySQL 5.6.38
분석도구 
Spark 2.1.2
Spark Mongodb 2.1.4
JAVA 1.8.151
1.3 Spark 
https://spark.apache.org/
버전은 2.1.2 
https://spark.apache.org/docs/2.1.2/

실행모드 -  Spark Standalone Mode
https://spark.apache.org/docs/2.1.2/spark-standalone.html
1.4 Mongodb Spark Connector 
https://www.mongodb.com/products/spark-connector
버전은 2.1.3
https://docs.mongodb.com/spark-connector/v2.1/java-api/

2. 개발 환경 설치&설정 
2.1 개요
개발 환경은 spark java api 및 mongodb spark  java driver를 활용하여 Spark를 동작시킬 수 있도록 작성 되었으며, mongo-java-drive 및 mysql-connector-java를 사용하여, Mongodb sharding 및 배치 상태등을 업데이트 할 수 있다.  
2.1 개발환경 셋팅 및 IDE 다운로드 
https://www.eclipse.org  - 최신버전 다운로드 및 설치 (2018-08 이상)
SVN - Eclips Marketplace를 통해, Subclipse 4.3.0 (혹은 그 이상) 다운로드 
JAVA - 1.8.151 - https://drive.google.com/file/d/1DijZBAn7m1J-5GSydwOUpcxtUxEPvIPd/view?usp=sharing
Maven 3.5.3 - https://drive.google.com/open?id=1zJfmDQnawlPJFZJH8oGtS0Ncye7VFavz 

	
2.2 SVN 저장소
저장소 주소 - svn://10.94.1.210/tracking

	
2.3 SVN Ignore 목록 



[SVN Ignored Resources 목록] !!  위 목록은 Commit 하지 않도록 주의

2.4프로젝트 IDE 구조 (옵션)
설치 공간이 C:\의 경우 아래과 같은 경로 설정을 추천하며, 이 설정은 자유롭게 조정할 수 있다. 

C:\techdev\ 
C:\techdev\maven - maven 3.5.3 다운로드 
C:\techdev\java - java 설치 경로 (eclipse 설치 전 미리 파일 다운로드 필요)
C:\techdev\project\tracking-analytics\eclipse - eclipse 설치 경로
C:\techdev\project\tracking-analytics\repository - maven repository 경로
C:\techdev\project\tracking-analytics\workspace - eclips workspace 경로 
2.5 Maven 설치 (옵션)
Maven 3.5.3 특정 폴더에 다운로드 후 
{Maven설치폴더}/conf/settings.xml를 편집기로 수정 후 

<localRepository>{Repository dir}</localRepository>

예시 - <localRepository>C:/marketing_techdev/repository/tracking-solutions</localRepository>

이후 eclipse -> windows ->Preferences에서 maven으로 검색   installations 선택 후 

 
 
setting.xml 파일에 디폴트 repository 설정을 아래처럼 변경 
이후 User Setting를 통해 setting.xml 설정 파일 적용     




3. 소스 체크아웃 / 빌드 테스트
3.1 Maven Multi Module 체크아웃 및 구성 
SVN 의 tracking-analytics / trunk 에서 모듈을 다운 받은 이후 
svn://10.94.1.210/tracking 등록 후 SE에게 계정 요청 함 
필수 프로젝트 혹은 전체 check out 진행
           
3.2 Maven Multi Module 구조 
Maven multi module project를 이용하여 프로젝트를 수행할 수 있다. 
Tracking-analytics-common모듈을 통해서, 여러가지 분석 어플리케이션을 제작할 수 있도록 구현되었다.
checkout 필수 모듈  + 프로젝트 모듈 1개 이상 선택하여 각 서비스별 모듈을 제작할 수 있다. 

프로젝트/모듈 명
상세
checkout 필수 여부
tracking-analytics
Maven Wrapper Project
O
> tracking-analytics-common
공통 분석 모듈
O
> tracking-analytics-core
WEB 데이터 분석


> tracking-analytics-mapp
APP 데이터 분석


> tracking-analytics-diagnostics
분석/진단 


> {추가 모듈}





pom.xml 수정 : <modules>에 체크아웃 받은 담당 모듈의 주석을 해제 한다.
<modules>
	<module>../tracking-analytics-common</module>	<!-- 통합 트래킹 공통  -->
	<module>../tracking-analytics-core</module>		<!-- Pixel/WEB 분석 -->
    	<module>../tracking-analytics-mapp</module>		<!-- Sdk App 분석  -->
    	<!--  <module>../tracking-analytics-diafnostics</module> 분석/진단 -->
  	</modules>
</project>
3.2 빌드 및 테스트 
 spark를 개발환경에서 동작시키려면 아래와 같은 프로세스를 거처서 실행해야 한다. 
 1번 maven instal은 처음만 실행하면 되며,  이후 배포가 필요한 경우,  2-3번을 반복하여 실행한다.  
maven build - install 
maven build - run (dev 설정 이후 )
junit test 실행
3.2.1  Maven Build Run 설정
Maven 프로젝트로 변환 

tracking-analytics  프로젝트에 좌클릭 -> Run AS -> Run configurations.. 클릭


Base driectory 에서 tracking-analytics 를 선택 

 Goals 에서 clean package -P dev (개발) clean package -P real (운영) 으로 입력 후 Run 버튼 클릭

주: 로컬 테스트 및 개발서버에서의 동작인 경우는 clean package -P dev로 빌드 후 junit및 개발 배포 진행
3.3 resources
각 maven module 프로젝트는 tracking.properties의 설정 파일을 resources에 포함되어 있어야 한다. 이는 각 모듈 구현시, 구현되어야 한다. 
주: src/main/resources는 classpath에 포함 되어야 함.(개발 테스트 진행 시)

구조는 아래와 같다. 



src/main/resources/dev 폴더는 개발 배포 시 사용되는 설정을 포함 
src/main/resources/real 폴더는 운영 배포 시 사용되는 설정을 포함
src/main/resources/ 폴더는 로컬개발에 필요한 설정을 포함 (대부분 개발 설정과 동일)

#JDBC mySQL 설정 
tracking.jdbc.driver=com.mysql.cj.jdbc.Driver
tracking.jdbc.url=jdbc:mysql://10.94.1.212:3306/tracking?characterEncode=utf8&serverTimezone=UTC
tracking.jdbc.user=tracking
tracking.jdbc.password=Xmfozldghk@!85

#Spark Mongodb 설정. 
spark.master=local[*]
tracking.spark.mongodb.input.uri=mongodb://10.94.1.216:30000/tracking.tracking
tracking.spark.mongodb.output.uri=mongodb://10.94.1.216:30000/tracking.tracking

#properties 
click.server.uri=https://10.94.1.134/tracking/collection/click
#Mongodb java driver
tracking.mongodb.uri=mongodb://10.94.1.216:30000 


3.4 Junit 테스트   
3.4.1 CommonJunitTest.java
maven build 성공 후,  CommonJunitTest.java를 상속받아 구현한다. 
모든 개발 테스트는 junit를 통해서 개별적으로 혹은 여러 클래스의 묶음으로 진행할 수 있다. 

@FixMethodOrder(MethodSorters.NAME_ASCENDING)
public class EventUserPixelTest extends CommonJunitTest{	
	private String processDateTime = "2017-08-01";
	
	@Before
	public void setUp() {
		super.atomicInteger = new AtomicInteger(0);
	}	

	@Test
	public void test1EventUserPixel() throws Exception {
		SparkSession sparkSession = SparkMongodbConnectionFactory.createSparkSession();	
		try{		
			//일 이벤트 생성 
			new EventUserPixel(EventUserPixel.EACH, EventUserPixel.DAILY).processDataSet(sparkSession, processDateTime);
		} catch (Exception e) {
			LogStack.batch.error("testEventUserPixel ERROR");	
			e.printStackTrace();
		} finally{
			sparkSession.stop();
		}
	}
	
	/**
	 * @throws Exception
	 */
	@Test
	public void test2EventUserCollectionPixel() throws Exception {
		SparkSession sparkSession = SparkMongodbConnectionFactory.createSparkSession();	
		try{		
			//일 이벤트 생성 
			new EventUserCollectionPixel().processDataSet(sparkSession, processDateTime);
		} catch (Exception e) {
			LogStack.batch.error("testEventUserCollectionPixel ERROR");	
			e.printStackTrace();
		} finally{
			sparkSession.stop();
		}
	}	
}




4. 공통 구성 
4.1 개요
Process
- Raw Data를 특정 스팩으로 미리 전처리 혹은 정제하여 Mongodb에 저장
- 재가공(재사용)시 활용 하거나, API를 통해 제공 되어야 할 (Feed / User / Audience) 데이터를 생성  
Report 
- Process 및 Analysis를 통해 생성된 데이터를 시간별/일별 리포트 형태로, 트랜스포메이션 후 최종 결과물을  RDBMS 에 저장
Analysis 
- 피처 엔지니어링, 모델학습, 모델평가 등 고급분석을 처리함 
- Spark Streaming 및 MLlib를 통해 예측 된 데이터 셋을 Mondodb에 저장   

위 구성 기준으로 아래와 같이 최종 결과물 (Report)를 생성할 수 있다. 

Process -> Report를 통해서 결과물 생성 
Analysis -> Report를 통해서 결과물 생성
Process & Analysis -> Report를 통해서 결과물 생성 
Process & Analysis -> Tracking API를 통해 외부 시스템 전달

4.2 프레임워크 논리구조
 
4.3 클래스 다이어그램 


4.4 CommonDataAnalytics  
CommonDataAnalytics - 최상위 추상클래스로 모든 처리의 공통요소를 가지고 있으며,  
필요한 공통 설정과, Spark의 구동에 필요한  공통 UDF(UserDefinedFunction)를 정의 함 

RunType - 각 CommonDataAnalytics 를 상속받은 클래스들의 동작형태를 정의 함 

batchjob - 구현된 각 클래스들을 한번의 실행으로 모두 처리함 이는 필요한 자원 및 메모리에 로드된 데이터를 공유하기 위한 옵션
each - 개별실행 하나의 클래스를 실행하기 위한 옵션 
주 : Spark cluster의 실행주기에 대한 이해 필요! - 여러가지 클래스를 한번에 실행 가능

rawDataBase - Mongodb의 수집된 데이터가 저장되어 있는 Mongodb database의 이름을 결정
processedDataBase - AbstractDataProcess를 상속받아 선 가공된  Mongodb database의 이름 결정 

CommonDataAnalytics 를 상속받아 아래, 추상 클래스를 구현한다. 
AbstractDataProcess - Process를 구현하기 위한 추상 클래스
AbstractDataReport - Report를 구현하기 위한 추상 클래스 
AbstractDataAnalysis - Analysis를 구현하기 위한 추상 클래스 

4.5 AbstractDataProcess 
Tracking Analytics의 Process를 구현하기 위한 추상 클래스이며, 대량 이벤트 Raw 데이터를 전처리를 위한 데이터 가공 및 API를 통해 타 시스템에 전달해야 하는 정제된  데이터를 다루는데 사용한다. CommonDataAnalytics.java 를 상속받고, DataProcess.java 인터페이스를 구현함. 

Raw Data Mongodb   	-> Processed Data Mongodb 
Raw Data Logfile 	-> Processed Data Mongodb
Raw Data Mongodb 	-> Processed Data Logfile
4.5.1 속성 
public final static int DEFAULT_INTERVAL_DAY = CodeMap.NG_ONE; // -1
public final static int DEFAULT_INTERVAL_HOUR = CodeMap.NG_ONE; // -1

public enum ProcessType {all, hourly, daily, days}
public final static String 	DAYS = "days";
public final static String 	ALL = "all";
public final static String 	MAX_HOUR_STR = "23";	
public final static int    	DAYS_3 = 3;	
public final static int    	DAYS_7 = 7;	
public final static int    	DAYS_14 = 14;
public final static int    	DAYS_28 = 28;

4.5.2 설명 
ProcessType  - 시간별, 일별, 일자별(3/7/14/28) 혹은 전체를 구현하기 위한 정의
hourly - 시간별
daily - 일별 
3days - 3일 누적 
7days - 7일 누적
14days - 14일누적
28days - 28일 누적
days - 일자별 (3/7/14/28)
all - 시간별, 일별, 일자별(3/7/14/28) 전체 
주 : 각 일자별 동작은 AbstractDataProcess를 상속받은 객체에서 직접 구현해야 한다. 
DEFAULT_INTERVAL_DAY  - 일 배치의 경우 실행일자 인터벌을 구하기 위한 정의함. (1일 전)
DEFAULT_INTERVAL_HOUR  - 시간 배치의 경우 실행시간 인터벌을 구하기 위한 정의함. (1시간 전)
processDate, processDateHour 등 시간에 관련된 모든 변수들이 실행 일자 기준으로 설정됨. 
주 : 실행일자 변경은 최종 구현된 클래스가 실행될 때, 생성자에서 처리할 수 있다.  
생성자 설명 -  processDate, processDateHour 등 시간에 관련된 모든 변수들이 실행 일자 기준으로 생성할 수 있다.  
AbstractDataProcess()
RunType each로 실행
processType ALL 로 실행
AbstractDataProcess(String inputRunType)
CommonDataAnalytics에 정의된 RunType를 수동으로 설정
processType ALL 로 실행
AbstractDataProcess(String inputRunType, String processType)
CommonDataAnalytics에 정의된 RunType를 수동으로 설정
processType를 수동으로 설정 후 실행 
4.5.3 DataProcess.java
public interface DataProcess {
	
	public boolean processDataSet(SparkSession sparkSession);
	public boolean processDataSet(SparkSession sparkSession, String processDateTime); 
}


processDataSet(SparkSession sparkSession) 
AbstractDataProcess의 생성자를 통한 기본 설정들을 실행 

processDataSet(SparkSession sparkSession, String processDateTime) 
AbstractDataProcess의 생성자를 통한 기본 설정 중 실행시간을 변경할 수 있음 
시간의 경우 yyyy-MM-dd HH 일별, 일자별(3/7/14/28)의 경우  yyyy-MM-dd 입력 가능 
주 : 일자별(3/7/14/28)의 경우 기준 일자로 3일전, 7일전, 14일전, 28전 내용이 처리되도록 구현해야함
4.5.4 클래스 다이어그램 

4.5.5 생성자 구현 
구현에서 지켜줘야 할 부분은, processType에 따라서 코드의 중복을 최소화 하여 작성하는 것을 목표로 하되 
각 개발자가 구현하고자 하는 방식으로 코드를 작성 하면 된다. 

단 아래 내용은 필수로 함.

AbstractDataProcess를 상속하고 DataProcess.java를 구현  
Spark 고수준 API를 활용할 것( Dataframe / DataSet / Spark SQL 등)
RunType each시 Raw데이터를 읽어 들이는 로직 필요
processType는 하나의 클래스에서 모두 구현할것 즉 하나의 기능이 여러개의 processType로 나뉘는 현상은 지양 할 것 (예 : FeedProcessDaily , FeedProcessHourly -> FeedProcess) 

 아래 내용은 개발 가이드라인으로, 참고 함

isValid() 함수를 통한 초기 셋팅 처리에 대한 설정 확인 
RawDataSQLTempView를 이용한 기본 데이터 셋팅함.  RunType이 each로 실행할 경우 실제 코드에 구현  
Mongodb에 수집된 혹은 저장된 raw data를  MongoSpark로 함 
getProcessType에 따라서 시간별, 일별, 일자별(3/7/14/28) 별로 분기
Sparksession.sql을 통해  트랜스포메이션 
저장 (overwrite or append)


4.6 AbstractDataReport 
Tracking Analytics의 Report를 구현하기 위한 추상 클래스로, Process나 Analysis를 통한 전처리 데이터를 spark cluster로 트랜스포메이션하여, 결과물을 RDBMS에 저장하기 위해 사용된다.  CommonDataAnalytics.java 를 상속받고, DataProcess.java 인터페이스를 구현함. 

Processed Data Mongodb   -> RDBMS report Data 
Analysis Data Mongodb   -> RDBMS report Data 
4.6.1 속성
/* 
 * all은 hourly + daily
 */
public enum ReportType {hourly, daily, all};
public final static int DEFAULT_INTERVAL_DAY = CodeMap.NG_ONE;
public final static int DEFAULT_INTERVAL_HOUR = CodeMap.NG_ONE;

private String reportMonth;
private String reportDate;	
private String reportHour;
private String reportDateHour;



4.6.2 설명
ReportType  - 시간별, 일별,  혹은 전체를 구현하기 위한 정의
hourly - 시간별  
daily - 일별
all - hourly + daily
 
DEFAULT_INTERVAL_DAY  - 일 배치의 경우 실행일자 인터벌을 구하기 위한 정의 (1일 전)
DEFAULT_INTERVAL_HOUR  - 시간 배치의 경우 실행시간 인터벌을 구하기 위한 정의 (1시간 전)
reportDate, reportDateHour 등 시간에 관련된 모든 변수들이 실행 일자 기준으로 설정
주 : 실행일자 변경은 최종 구현된 클래스가 실행될 때, 생성자에서 처리할 수 있음 

4.6.3 DataReport.java
public interface DataReport {

	public boolean reportsDataSet(SparkSession sparkSession);
	public boolean reportsDataSet(SparkSession sparkSession,  String reportDateTime);
}

reportDataSet(SparkSession sparkSession) 
AbstractDataReport의 생성자를 통한 기본 설정들을 실행 

reportDataSet(SparkSession sparkSession, String processDateTime) 
AbstractDataReport의 생성자를 통한 기본 설정 중 실행시간을 변경할 수 있음 
시간의 경우 yyyy-MM-dd HH 일별의 경우  yyyy-MM-dd 입력 가능 
ALL의 경우 yyyy-MM-dd 입력 
4.6.4 클래스 다이어그램

4.6.5 구현 
구현에서 지켜줘야 할 부분은, reportType 따라서 
hourly - 각 시간별로 동작하도록 제작
daily - 일별로 동작하도록 제작 
all - 일별로 동작하되 hourly의 경우 0~23시간 각 시간별 배치가 모두 처리 되도록 구현 

process와 마찬가지로, 아래 내용은 필수로 함.
AbstractDataReport를 상속하고 DataReport.java를 구현  
Spark 고수준 API를 활용할 것( Dataframe / DataSet / Spark SQL 등)
RunType each시 Raw데이터를 읽어 들이는 로직 필요
reportType는 하나의 클래스에서 모두 구현할것 즉 하나의 기능이 여러개의 reportType로 나뉘는 현상은 지양할것 (예 : FeedProcessDaily , FeedProcessHourly -> FeedProcess) 

 아래 내용은 개발 가이드라인으로, 참고함 (Process와 동일함)

isValid() 함수를 통한 초기 셋팅 처리에 대한 설정 확인 
RawDataSQLTempView를 이용한 기본 데이터 셋팅함.  RunType이 each로 실행할 경우 실제 코드에 구현  
Mongodb에 수집된 혹은 저장된 raw data를  MongoSpark로 함 
getProcessType에 따라서 시간별, 일별로 분기
Sparksession.sql을 통해  트랜스포메이션 
저장 (overwrite or append)
5. 공통 컴포넌트 
5.1 패키지 구조 

위와 같이 패키지가 구성되어 있다. 
최상위 패키지는, 프레임워크를 구성하기 위한 추상 클래스와 interface로 구성되어 있다. 

5.2 dataset 
dataset은 spark dataset를 구성하기 위한 추상 클래스를 포함하고 있다. 
MongodbEntity - Mongodb를 사용하기 위한 ObjectId를 포함
AbstractTrackingDataSet - Tracking Analytics에서 사용하는 pixel / sdk의 수집 데이터를 구성하는 기본값들을 포함
public abstract class AbstractTrackingDataSet extends MongodbEntity{	
	private String trackingTypeCode;
	private String trackingEventCode;
	private String logDateTime;
	private Timestamp isoDate;
}

위 스팩은 9. Document_정의서_v1.x의 Raw data 구성 참조 
5.3  factory
Factory method pattern으로 구현된 자주 사용되는 method에 대한 구현체이다. 
 
MongodbFactory - 분석 동작 시 필요에 따라서, Mongodb collection 및 index, shard생성을 위하여 사용할 된다. mongodb spark  java driver의 경우, spark 본질적인 동작에만 관여하므로, 필요에 따라 mongodb 자체를 컨트롤이 필요한 경우가 생길 때, 사용된다. 
SparkJdbcConnectionFactory - Spark JDBC처리를 위한 기본 동작을 제공한다. 
SparkMongodbConnectionFactory - Spark Mongodb 처리를 위한 기본 동작을 제공한다. 

5.4 map
 각 상수(constant)를 제공하기 위한 클래스이다. 
CodeMap - 각 코드를 작성하기 위한 상수를 제공
MongodbMap - Mongodb의 사용을 위해 정의된 상수를 제공
ExceptionMap - 예외처리를 사용하기 위한 정의된 상수를 제공 
 주 : 각 모듈 프로젝트에 필요한 내용들은 각 프로젝트에서 특정 패키지에 상수를 정의하여 사용한다. 

5.5 test
jUnit를 사용하기 위한 공통 클래스를 제공한다. 

5.6 util 
각 코드를 작성하기위한 도구를  제공한다. 
DateUtil - Date관련된 메소드를 제공 
HttpUtil - 테스트를 위한 HTTP Util을 제공 
LogStack - org.apache.commons.logging.LogFactory를 사용하기 위한 정의를 한다. 
PropertyLoader - .properties 파일을 읽기 위한 도구를 제공
StringEncryptUtil - 문자열 암호/복호를 위한 도구를 제공
StringUtil - 문자열을 제어하는 도구를 제공

5.6.1 PropertyLoader 사용 

resources/ 폴더에 있는 tracking.properties 적극 활용하여, 하드코딩되는 부분을 방지 한다. 
각 구현 클래스에서는 아래와 같이 사용할 수 있다.  

tracking.properties 일부 내용 

tracking.spark.mongodb.input.uri=mongodb://10.94.1.216:30000/tracking.tracking
tracking.spark.mongodb.output.uri=mongodb://10.94.1.216:30000/tracking.tracking
3rdparty.spark.mongodb.input.uri=mongodb://10.94.1.216:30000/tracking.tracking

CommonDataAnalytics를 상속받아 구현(예제)

public class RunDailyAnalytics extends CommonDataAnalytics{	
	private final static String 3RDPARTY_INPUT_URI = PropertyLoader.getProperty("3rdparty.spark.mongodb.input.uri");
	private final static String OUTPPUT_URI = PropertyLoader.getProperty("tracking.spark.mongodb.output.uri");
	
	public static void main(String[] args) {
		runDailyProcess(args);
		runDailyReport(args);
	}	
	private static void runDailyProcess(String[] args) {
		SparkSession sparkSession = SparkMongodbConnectionFactory.createSparkSession(3RDPARTY_INPUT_URI, OUTPPUT_URI);



5.7 Loggin
 TrackingAnalytics는  org.apache.commons.logging.LogFactory를 사용 하여 com.dmcmedia.tracking.analytics.common.util.LogStack를 구현한다.  
LogStack은 아래와 같이, 각 상수로 동작 위치에 따라 구분하여 사용하고 있으며, 

public class LogStack{
    public static final Log process = LogFactory.getLog("log.process");	//porcess 구현  시 
    public static final Log analysis = LogFactory.getLog("log.analysis"); //analysis 구현 시 
    public static final Log report = LogFactory.getLog("log.report"); // report 구현 시 
…
}


각 동작 범위에 따라서 아래와 같이 로그를 남길 수 있다.
}catch(Exception e){
	LogStack.report.error(ExceptionMap.REPORT_EXCEPTION + " "+ this.getClass().getSimpleName());
	LogStack.report.error(e);
}
return true;

아래와 같이 내용을 확인할 수 있다. 
19/05/20 14:44:13 INFO SparkSqlParser: Parsing command: T_TRK_MEDIA
19/05/20 14:44:13 INFO SparkSqlParser: Parsing command: T_TRK_CAMPAIGN
19/05/20 14:44:13 ERROR report: REPORT EXCEPTION TrackingLinkReport
19/05/20 14:44:13 ERROR {Error Message}

5.8 SparkSession 생성 및 사용   
SpakrSession 생성 시 input 및  output 저장소를 연결할 수 있으며, Tracking RDBMS(MySQL)를 사용할 때 SparkJdbcConnectionFactory를 Mongodb를 사용할 시,  SparkMongodbConnectionFactory를 이용하여 
생성할 수 있다. (권장/ main class에서 )

ConnectionFactory의 경우는 일반적으로 input output 및 app Name을 설정할 수 있으며, 필요에 따라서 main 패키지의 실행 클래스에 재정의 하여 사용할 수 있다 이후,  DataProcess, DataReport, DataAnalysis 인터페이스를 상속받은 클래스들의 집합을 실행할 시 생성한다.

아래는 tracking.properites에 정의된, tracking.spark.mongodb.input.uri tracking.spark.mongodb.output.uri
을 사용하여 SparkSession을 생성하는 예제이다. 
public static void main(String[] args) {

    SparkSession sparkSession = SparkMongodbConnectionFactory.createSparkSession();

    /* Pixel Process
     * 1. ProductsFeedPixelProcess - Feed 생성 (1일/3일/7일/14일/28일)
     * 2. AudiencePixelProcess - pCid 별 오디언스 데이터 생성 (1일/3일/7일/14일/28일)
     * 3. NewUserPixelProcess - pixel 기준 신규 유저 (일)
     * */
    new EventUserPixel(BATCHJOB, DAILY).processDataSet(sparkSession); // DataProcess를 구햔힌 클래스
    new EventUserCollectionPixel(BATCHJOB).processDataSet(sparkSession);
    new EventNewUserPixel(BATCHJOB).processDataSet(sparkSession);

......
}

아래는  tracking.properites에 추가로 정의된, 설정으로, input, ouput를 설정하는 예제이다. 

public class RunDailyAnalytics extends CommonDataAnalytics{	
	private final static String 3RDPARTY_INPUT_URI = PropertyLoader.getProperty("3rdparty.spark.mongodb.input.uri");
	private final static String OUTPPUT_URI = PropertyLoader.getProperty("tracking.spark.mongodb.output.uri");
	
	public static void main(String[] args) {
		runDailyProcess(args);
		runDailyReport(args);
	}	
	private static void runDailyProcess(String[] args) {
		SparkSession sparkSession = SparkMongodbConnectionFactory.createSparkSession(3RDPARTY_INPUT_URI, OUTPPUT_URI);
		try{
			//실행해야할 일 배치 
		} catch (Exception e) {
			LogStack.batch.error(e);	
		} finally{
			sparkSession.stop();
		}	
	}
	
	private static void runDailyReport(String[] args) {
		SparkSession sparkSession = SparkMongodbConnectionFactory.createSparkSession();
		try{
			//실행해야할 일 배치 
		} catch (Exception e) {
			LogStack.batch.error(e);	
		} finally{
			sparkSession.stop();
		}	
	}
}



또한 구현시,  DataProcess, DataReport, DataAnalysis 구현 시, DataSet 혹은 DataFrame에 설정을, 가변적으로,  변경할 수 있다. 

private final static String SPARK_MONGODB_3RDPARTY_INPUT_URI = PropertyLoader.getProperty("3rdparty.spark.mongodb.input.uri");
	private final static String SPARK_MONGODB_OUTPPUT_URI = PropertyLoader.getProperty("tracking.spark.mongodb.output.uri");

Dataset<CollectionUser> previousUserDS = MongoSpark.load(jsc, ReadConfig.create(sparkSession)
		.withOption("uri",SPARK_MONGODB_3RDPARTY_INPUT_URI)
		.withOption("database", MongodbMap.DATABASE_PROCESSED_USER)
		.withOption("collection", getPreviousProcessDate() +  MongodbMap.COLLECTION_PIXEL_USER))
		.toDS(CollectionUser.class);

Dataset<CollectionUser> evenetUserDS = MongoSpark.load(jsc, ReadConfig.create(sparkSession)
		.withOption("uri",SPARK_MONGODB_3RDPARTY_INPUT_URI)
		.withOption("database",getProcessedDataBase())
		.withOption("collection", getProcessDate() +  MongodbMap.COLLECTION_PIXEL_EVENT_USER))
		.toDS(User.class);



mongodb user/password를 설정을 통해 사용하려면 아래와 같이 설정한다. mongodb://<userName>:<password>@<ip>:27017/myDatabase.myCollection?authSource=admin

6. 프로젝트 패키지 구성 
각 Maven 모듈 프로젝트는 아래와 같은 기본적인 구성을 가지고 생성한다. 

com.dmcemdia.tracking.analytics.{모듈프로젝트명}.analysis
com.dmcemdia.tracking.analytics.{모듈프로젝트명}.main
com.dmcemdia.tracking.analytics.{모듈프로젝트명}.process
com.dmcemdia.tracking.analytics.{모듈프로젝트명}.report

analysis - Analysis 동작을 위한 상위 패키지
main - Analysis, Process, Report 동작을 실행하기 위한 main 클래스 집합의 상위 패키지 
process - Process 동작을 위한 상위 패키지
report - Report 동작을 위한 상위 패키지 
dateset - Spark DataSet를 사용하기 위한 클래스 집합의 상위 패키지 
 
주 : 위 패키지 외에 구축에 필요한 부분에 대해서는 따로 패키지를 생성하여 진행한다. 

