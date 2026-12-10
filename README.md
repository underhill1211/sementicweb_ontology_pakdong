1. 팀원별 역할

1) 박우정 - 기존 CQ 확인 및 신규 CQ 제작, OntoClean 메타속성표 작성, SHACL 검증 후 CQ와 연결, 리포트 내용 검토 

2) 문성하 - Oops!(오류로 대신 askWol 사용) 사용 후 결함 수정, SHACL 검증, 리포트 작성, 발표




2. ai 사용 주요 내역 (kingoGPT 사용)

(온톨로지 데이터) protege로 만든 이 온톨로지에서 사람과 판소리 바탕, 사람과 유파를 연결하려면 어떻게 수정해야?

답변: 문제: 사람에게 사건용 속성을 사용하고 있습니다
현재 aboutWork와 inSchool은 사람이 아니라 사건을 연결하도록 정의되어 있습니다.


표 복사
속성	현재 domain	현재 range
aboutWork	HolderRecognition 또는 Transmission	PansoriWork
inSchool	Transmission	School
그런데 박만순 등의 사람에게도 이 속성을 사용하고 있습니다.


xml

코드 복사
<aboutWork rdf:resource="http://example.org/pakdong/ext#Chunhyangga"/>
<inSchool rdf:resource="http://example.org/pakdong/ext#Dongpyeonje"/>
OWL의 domain은 입력 제한이 아니라 타입 추론 규칙입니다. 따라서 사람에게 inSchool을 사용하면 그 사람을 Transmission으로도 추론합니다. 현재 Person과 Transmission은 서로 배타적이므로 온톨로지가 비일관적이 됩니다.

aboutWork도 사람을 사건 클래스들의 합집합에 속하도록 추론하므로, 현재 배타성 선언과 충돌합니다.

✅ 권장 수정: 사람용 속성을 별도로 추가하기
사람의 관계와 사건의 관계를 구분하는 것이 가장 명확합니다.


표 복사
속성	domain	range	의미
hasRepertoire 신규	Person	PansoriWork	사람이 보유·구사하는 바탕
affiliatedWithSchool 신규	Person	School	사람이 속하거나 연관된 유파
aboutWork 유지	HolderRecognition 또는 Transmission	PansoriWork	인정·전승 사건이 다루는 바탕
inSchool 유지	Transmission	School	전승 사건의 유파
신규 속성의 RDF/XML
다음 내용을 기존 객체 속성 선언 부분에 추가하세요.


xml

코드 복사
<owl:ObjectProperty rdf:about="http://example.org/pakdong/ext#hasRepertoire">
    <rdfs:domain rdf:resource="http://example.org/pakdong/ext#Person"/>
    <rdfs:range rdf:resource="http://example.org/pakdong/ext#PansoriWork"/>
    <rdfs:label xml:lang="ko">보유·구사하는 바탕</rdfs:label>
    <rdfs:comment xml:lang="ko">사람이 보유하거나 구사하는 판소리 바탕을 연결한다.</rdfs:comment>
</owl:ObjectProperty>

<owl:ObjectProperty rdf:about="http://example.org/pakdong/ext#affiliatedWithSchool">
    <rdfs:domain rdf:resource="http://example.org/pakdong/ext#Person"/>
    <rdfs:range rdf:resource="http://example.org/pakdong/ext#School"/>
    <rdfs:label xml:lang="ko">관련 유파</rdfs:label>
    <rdfs:comment xml:lang="ko">사람이 속하거나 관련되는 판소리 유파를 연결한다.</rdfs:comment>
</owl:ObjectProperty>
사람 개체의 속성만 교체하기
예를 들어 박만순은 다음처럼 수정합니다.


xml

코드 복사
<owl:NamedIndividual rdf:about="http://example.org/pakdong/ext#Bak_Mansun">
    <rdf:type rdf:resource="http://example.org/pakdong/ext#Person"/>

    <hasRepertoire rdf:resource="http://example.org/pakdong/ext#Chunhyangga"/>
    <hasRepertoire rdf:resource="http://example.org/pakdong/ext#Jeokbyeokga"/>
    <affiliatedWithSchool rdf:resource="http://example.org/pakdong/ext#Dongpyeonje"/>

    <rdfs:label xml:lang="ko">박만순</rdfs:label>
    <skos:closeMatch rdf:datatype="http://www.w3.org/2001/XMLSchema#anyURI">https://www.wikidata.org/wiki/Q12596623</skos:closeMatch>
</owl:NamedIndividual>
모든 Person 개체에서 aboutWork를 hasRepertoire로 교체합니다.
모든 Person 개체에서 inSchool을 affiliatedWithSchool로 교체합니다.
전승·보유자 인정 개체의 기존 속성은 그대로 유지합니다.
기존의 잘못된 속성을 남겨두고 새 속성만 추가하면 충돌은 해소되지 않습니다.

🛠️ Protégé에서 수정하는 순서
Object properties 탭에서 hasRepertoire를 생성합니다.
Domains: Person
Ranges: PansoriWork
affiliatedWithSchool을 생성합니다.
Domains: Person
Ranges: School
Individuals 탭에서 사람 개체를 선택합니다.
Object property assertions의 기존 aboutWork, inSchool 관계를 삭제합니다.
같은 대상을 신규 속성으로 다시 연결합니다.
Reasoner를 실행하여 일관성을 확인합니다.
주의: 신규 속성을 기존 aboutWork, inSchool의 하위 속성으로 만들지 마세요. 기존 속성의 domain 추론이 그대로 적용되어 같은 충돌이 발생합니다.


------