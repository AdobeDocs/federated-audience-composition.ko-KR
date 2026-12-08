---
audience: end-user
title: Experience Platform UI 내에서 Federated 데이터베이스와의 연결 만들기 및 관리
description: Experience Platform UI 내에서 Federated 데이터베이스와의 연결을 만들고 관리하는 방법을 알아봅니다.
TQID: https://experienceleague.adobe.com/6-pzawt2ndn2MKLyYLXPMy-ec1SIOsQI5frTt9IqOX0
product_v2:
  - id: d0a3eab4-7b10-4d96-a71e-6c0f8e7b7c87
    internal-label: CX Enterprise
feature_v2:
  - id: fc7979f3-56c3-43ca-9784-f1ea3dc69c4b
    internal-label: Integrations
topic_v2:
  - id: c7d04a2c-412a-4c9d-9d7a-4456eaa5adeb
    internal-label: Governance
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 10dcdd07bea2a69db4f2413faa7979d3c58de318
workflow-type: tm+mt
source-wordcount: '4460'
ht-degree: 7%
---
# Experience Platform UI에서 연결 만들기

>[!AVAILABILITY]
>
>새로운 통합 연결 경험은 일부 고객만 사용할 수 있습니다. 자세한 내용은 Adobe 고객 지원 센터에 문의하십시오.
>
>새 연결 환경에 액세스할 수 없는 경우 [연결 개요](./home.md)를 읽어 보십시오.
>
>연결에 액세스하려면 다음 권한 중 하나가 필요합니다.
>
>-**페더레이션 데이터베이스 관리**
>-**페더레이션 데이터베이스 보기**
>
>필요한 권한에 대한 자세한 내용은 [액세스 제어 안내서](/help/governance-privacy-security/access-control.md)를 참조하십시오.

Experience Platform Federated Audience Composition을 사용하면 서드파티 데이터 웨어하우스에서 대상을 구축 및 강화하고 해당 대상을 Adobe Experience Platform으로 가져올 수 있습니다.

## 지원되는 데이터베이스 {#supported-databases}

>[!CONTEXTUALHELP]
>id="platform_sources_snowflake_privatekey"
>title="비공개 키"
>abstract="임시 빈 콘텐츠."

>[!CONTEXTUALHELP]
>id="platform_sources_snowflake_keyfilepath"
>title="키 파일 경로"
>abstract="임시 빈 콘텐츠."

페더레이션 데이터베이스와 Adobe Experience Platform을 사용하여 작업하려면 먼저 두 소스 간에 연결을 설정해야 합니다. Federated Audience Composition을 사용하여 다음 데이터베이스에 연결할 수 있습니다.

- Amazon Redshift
- Azure Synapse Analytics
- DataBrick
- Google BigQuery
- Microsoft Fabric
- Oracle
- Snowflake
- Teradata
- Vertica Analytics

## 연결 만들기 {#create}

>[!CONTEXTUALHELP]
>id="platform_sources_serverip"
>title="서버 IP"
>abstract="데이터베이스에 연결하기 위해 허용 목록에 추가된 상태로 유지해야 하는 IP 주소입니다."

연결을 만들려면 **[!UICONTROL 연결]** 섹션에서 **[!UICONTROL 원본]**&#x200B;을(를) 선택하십시오.

소스 카탈로그가 나타납니다. 조직에 사용 가능한 페더레이션 데이터베이스 목록을 보려면 **[!UICONTROL 페더레이션 데이터]**&#x200B;를 선택하십시오.

![원본 카탈로그 내의 페더레이션 데이터 섹션이 강조 표시됩니다.](/help/connections/assets/integrated/federated-data-sources.png)

페더레이션 데이터베이스 유형을 선택한 후에는 새 연결을 만드는 경우 **[!UICONTROL 설정]**&#x200B;을 선택하고 기존 연결을 사용하는 경우 **[!UICONTROL 데이터 추가]**&#x200B;를 선택하십시오.

계정 연결 페이지가 나타납니다. **기존** 계정을 사용하거나 **새** 계정을 만들 수 있습니다.

### 기존 계정 {#existing-account}

**[!UICONTROL 기존 계정]**&#x200B;을(를) 선택하면 이전에 만든 소스 연결 중 하나를 선택할 수 있습니다.

![기존 계정 섹션의 예가 표시됩니다.](/help/connections/assets/integrated/existing-account.png)

>[!NOTE]
>
>개인 링크 또는 VPN을 사용하여 보안 연결을 요청하려면 **반드시**&#x200B;에 Privacy and Security Shield 또는 Healthcare Shield 라이선스가 있어야 합니다.

### 새 계정 {#new-account}

**[!UICONTROL 새 계정]**&#x200B;을 선택하면 연결 세부 정보 페이지가 표시됩니다. 이 페이지에서는 계정 이름, 설명 및 계정 인증 세부 정보를 포함하여 연결에 대한 세부 정보를 설정할 수 있습니다. 계정 인증 섹션은 이전에 선택한 데이터베이스 유형에 따라 다릅니다.

>[!BEGINTABS]

>[!TAB Amazon Redshift]

>[!AVAILABILITY]
>
>Amazon Redshift AWS, Amazon Redshift Spectrum 및 Amazon Redshift Serverless만 지원됩니다.
>
>또한 개인 링크를 통한 외부 Amazon Redshift 데이터 웨어하우스에 대한 보안 액세스가 지원됩니다.

Amazon Redshift를 선택한 후 다음 세부 사항을 추가할 수 있습니다.

| 필드 | 설명 |
| ----- | ----------- |
| 서버 | 데이터 소스의 이름입니다. |
| 계정 | 계정의 사용자 이름. |
| 암호 | 계정의 암호입니다. |
| 데이터베이스 | 데이터베이스의 이름입니다. 서버 이름에 이 필드를 지정하면 이 필드를 비워 둘 수 있습니다. |
| 작업 스키마 | 작업 테이블에 사용할 데이터베이스 스키마의 이름입니다. 이 기능에 대한 자세한 내용은 [Amazon 스키마 설명서](https://docs.aws.amazon.com/redshift/latest/dg/r_Schemas_and_tables.html){target="_blank"}에서 확인할 수 있습니다.<br/><br/>**참고:** 이 스키마에 연결하는 데 필요한 권한이 있으면 임시 데이터 처리에 사용되는 스키마를 포함하여 데이터베이스의 모든 스키마를 사용할 수 있습니다. 그러나 **반드시**&#x200B;은(는) 동일한 데이터베이스를 사용하여 여러 샌드박스를 연결할 때 고유한 작업 스키마를 사용합니다. |

>[!TAB Azure Synapse 분석]

>[!NOTE]
>
>Azure Synapse Analytics를 사용하여 보안 연결을 만들려면 Adobe 고객 지원 센터 담당자에게 문의하십시오.

Azure Synapse Analytics를 선택한 후 다음 세부 정보를 추가할 수 있습니다.

| 필드 | 설명 |
| ----- | ----------- |
| 서버 | Azure Synapse 서버의 URL입니다. |
| 계정 | Azure 앱 등록의 응용 프로그램 ID(**클라이언트 ID**)입니다. |
| 암호 | Azure 응용 프로그램의 **클라이언트 암호** 값입니다. |
| 데이터베이스 | 데이터베이스의 이름입니다. 서버 이름에 이 필드를 지정하면 이 필드를 비워 둘 수 있습니다. |
| 옵션 | 연결에 대한 추가 옵션. Azure Synapse Analytics의 경우 커넥터에서 지원하는 인증 유형을 지정할 수 있습니다. 현재 Federated Audience Composition은 `ActiveDirectoryMSI`을(를) 지원합니다. 연결 문자열에 대한 자세한 내용은 Microsoft 설명서의 [연결 문자열 예제 섹션](https://learn.microsoft.com/en-us/sql/connect/odbc/using-azure-active-directory?view=sql-server-ver15#example-connection-strings){target="_blank"}을 참조하십시오. |

또는 서비스 주체 인증을 사용하여 Azure Synapse Analytics 연결을 안전하게 구성할 수 있습니다. 프로덕션 등급 통합과 자동화 시나리오에 서비스 주체 인증을 사용해야 합니다.

+++ 전제 조건

서비스 주체 인증을 설정하기 전에 다음 사전 요구 사항을 알아 두십시오.

- Microsoft Entra ID에 대한 액세스 권한이 있는 Azure 구독
- Azure Synapse 작업 공간 및 데이터베이스
- 앱 등록을 만들 수 있는 권한
- Azure Synapse 데이터베이스 역할 관리 권한
- 페더레이션 데이터베이스 구성을 업데이트할 수 있는 권한

+++

Azure 포털 내에서 먼저 새 앱 등록을 만들어야 합니다. 응용 프로그램에 고유한 이름을 지정한 후 **등록**&#x200B;을 선택합니다. **개요** 페이지가 나타납니다. **응용 프로그램(클라이언트) ID** 및 **디렉터리(테넌트) ID** 값을 참고하십시오.

![개요 페이지의 응용 프로그램(클라이언트) ID가 강조 표시됩니다.](/help/connections/assets/home/azure-client-id.png)

새로 등록된 응용 프로그램에서 **인증서 및 암호**&#x200B;를 선택합니다. 여기에서 **클라이언트 암호** 섹션 내에서 **새 클라이언트 암호**&#x200B;을 선택하여 새 클라이언트 암호를 만드십시오. 설명 및 만료일을 제공한 후 **추가**&#x200B;를 선택하여 클라이언트 암호를 생성합니다.

>[!IMPORTANT]
>
>클라이언트 암호를 생성한 후 **클라이언트 암호 값**&#x200B;을 복사하여 안전하게 저장하세요. 이 값은 **다시 표시되지 않습니다**.

클라이언트 암호를 생성했으므로 리소스에 **서비스 주체** ID를 부여했는지 확인해야 합니다.

리소스에 ID를 할당하는 방법에 대한 자세한 내용은 [Azure Synapse Analytics에 대한 관리되는 ID 안내서](https://learn.microsoft.com/en-us/azure/synapse-analytics/synapse-service-identity)를 참조하십시오.

Azure 측 구성을 모두 완료했으므로 이제 Federated-Audience-Composition 측 구성을 설정할 수 있습니다.

Azure Synapse 연결 내에서 다음 구성 세부 사항을 설정합니다.

| 필드 | 설명 |
| ----- | ----------- |
| 서버 | Azure Synapse 서버의 URL입니다. |
| 계정 | Azure 앱 등록의 응용 프로그램 ID(**클라이언트 ID**)입니다. |
| 암호 | Azure 응용 프로그램의 **클라이언트 암호** 값입니다. |
| 데이터베이스 | 데이터베이스의 이름입니다. 서버 이름에 이 필드를 지정하면 이 필드를 비워 둘 수 있습니다. |
| 옵션 | 연결에 대한 추가 옵션. 서비스 사용자 인증을 사용하려면 `Authentication="ActiveDirectoryServicePrincipal"`을(를) 설정해야 합니다. |

>[!TAB DataBricks]

>[!NOTE]
>
>비공개 링크를 통해 외부 DataBricks 데이터 웨어하우스에 대한 보안 액세스가 지원됩니다. 여기에는 개인 링크를 통해 Amazon Web Services(AWS)에서 호스팅되는 DataBrick 데이터베이스와 VPN을 통해 Microsoft Azure에서 호스팅되는 DataBrick 데이터베이스에 대한 보안 연결이 포함됩니다. 보안 액세스를 설정하는 데 도움이 필요한 경우 Adobe 담당자에게 문의하십시오.

DataBricks를 선택한 후 Federated Audience Composition과 연결할 때 사용할 인증 방법을 선택할 수 있습니다.

**[!UICONTROL 기본 인증]**&#x200B;을 선택하면 다음 로그인 세부 정보를 추가할 수 있습니다.

| 필드 | 설명 |
| ----- | ----------- |
| 서버 | DataBricks 서버의 이름입니다. |
| 암호 | DataBricks 서버에 대한 액세스 토큰입니다. 이 값에 대한 자세한 내용은 개인 액세스 토큰에 대한 [DataBricks 설명서](https://docs.databricks.com/aws/en/dev-tools/auth/pat){target="_blank"}를 참조하십시오. |

**[!UICONTROL OAuth2 인증 코드]**&#x200B;을(를) 선택하는 경우 다음 세부 정보를 추가할 수 있습니다.

| 필드 | 설명 |
| ----- | ----------- |
| 서버 | DataBricks 서버의 이름입니다. |
| 클라이언트 ID | DataBricks 서버의 클라이언트 ID입니다. 이 필드는 OAuth 2.0 인증 중에 애플리케이션을 식별하는 데 사용되며 프로젝트의 사용자 이름처럼 작동합니다. |
| 클라이언트 시크릿 | DataBricks 서버의 클라이언트 암호입니다. 이 기밀 자격 증명은 클라이언트 ID와 함께 발급되며 프로젝트의 암호처럼 작동합니다. |
| 액세스 범위 | DataBricks 서버 내에서 OAuth 토큰이 승인된 범위를 나열하는 미리 채워진 정보입니다. |

**[!UICONTROL 서비스 사용자 인증]**&#x200B;을 선택하면 다음 세부 정보를 추가할 수 있습니다.

| 필드 | 설명 |
| ----- | ----------- |
| 서버 | DataBricks 서버의 이름입니다. |
| 클라이언트 ID | DataBricks 서버의 클라이언트 ID입니다. 이 필드는 프로젝트의 사용자 이름처럼 작동합니다. |
| 클라이언트 시크릿 | DataBricks 서버의 클라이언트 암호입니다. 이 필드는 프로젝트의 암호처럼 작동합니다. |

로그인 세부 정보를 입력한 후 다음 정보를 추가할 수 있습니다.

| 필드 | 설명 |
| ----- | ----------- |
| HTTP 경로 | 클러스터 또는 웨어하우스에 대한 경로입니다. 경로에 대한 자세한 내용은 연결 세부 정보에 대한 [DataBricks 설명서](https://docs.databricks.com/aws/en/integrations/compute-details){target="_blank"}를 참조하십시오. |
| 카탈로그 | DataBricks 카탈로그의 이름입니다. DataBricks의 카탈로그에 대한 자세한 내용은 카탈로그에 대한 [DataBricks 설명서를 참조하십시오](https://docs.databricks.com/aws/en/catalogs/){target="_blank"} |
| 작업 스키마 | 작업 테이블에 사용할 데이터베이스 스키마의 이름입니다. <br/><br/>**참고:** 이 스키마에 연결하는 데 필요한 권한이 있으면 임시 데이터 처리에 사용되는 스키마를 포함하여 데이터베이스에서 **any** 스키마를 사용할 수 있습니다. 그러나 **반드시**&#x200B;은(는) 동일한 데이터베이스를 사용하여 여러 샌드박스를 연결할 때 고유한 작업 스키마를 사용합니다. |
| 옵션 | 연결에 대한 추가 옵션. 다음 표에는 사용 가능한 옵션이 나열되어 있습니다. |

DataBricks의 경우 다음과 같은 추가 옵션을 설정할 수 있습니다.

| 옵션 | 설명 |
| ------- | ----------- |
| TimeZoneName | 사용할 표준 시간대의 이름입니다. 이 값은 `TIMEZONE` 세션 매개 변수를 나타냅니다. 시간대에 대한 자세한 내용은 시간대에 대한 [DataBricks 설명서](https://docs.databricks.com/aws/en/sql/language-manual/parameters/timezone#:~:text=The%20system%20default%20is%20UTC%20입니다.){target="_blank"}를 참조하십시오. |

>[!TAB Google BigQuery]

>[!NOTE]
>
>VPN을 통해 외부 Google BigQuery 데이터 웨어하우스에 안전하게 액세스할 수 있습니다.

Google BigQuery를 선택한 후 Federated Audience Composition에 연결할 때 사용할 인증 방법을 선택할 수 있습니다.

**[!UICONTROL 기본 인증]**&#x200B;을 선택하면 다음 로그인 정보를 추가할 수 있습니다.

| 필드 | 설명 |
| ----- | ----------- |
| 서비스 계정 | 서비스 계정의 이메일 주소입니다. 자세한 내용은 [Google Cloud Service 계정 설명서](https://cloud.google.com/iam/docs/service-accounts-create){target="_blank"}를 참조하십시오. |
| 키 파일 경로 | Google Cloud에서 다운로드한 그대로 Google Cloud 서비스 계정 키 파일의 전체 JSON 콘텐츠를 붙여넣습니다. 여는 중괄호(`{`)부터 닫는 중괄호(`}`)까지 전체 JSON 개체를 포함합니다.<br><br>**중요:** **키 파일 경로** 필드에는 파일 경로가 아닌 서비스 계정 키 파일의 전체 JSON 콘텐츠가 필요합니다. 파일 경로, 부분 JSON 콘텐츠 또는 키 파일의 수정된 버전을 입력하지 마십시오. |

**[!UICONTROL OAuth2 인증 코드]**&#x200B;을(를) 선택하는 경우 다음 로그인 정보를 추가할 수 있습니다.

>[!NOTE]
>
>OAuth 2.0을 사용하여 Google BigQuery에 연결하기 전에 Google Cloud 프로젝트에서 리디렉션 URL을 구성해야 합니다. OAuth 2.0 클라이언트 ID 구성 아래의 Google Cloud 프로젝트에 리디렉션 URL `https://fac-oauth.adobe.io/oauth`을(를) 추가합니다.

| 필드 | 설명 |
| ----- | ----------- |
| 클라이언트 ID | Google BigQuery 프로젝트의 클라이언트 ID. 이 필드는 프로젝트의 사용자 이름처럼 작동합니다. |
| 클라이언트 시크릿 | Google BigQuery 프로젝트의 클라이언트 암호입니다. 이 필드는 프로젝트의 암호처럼 작동합니다. |
| 액세스 범위 | OAuth 토큰이 Google Cloud 리소스 내에 승인된 범위를 나열하는 미리 채워진 정보입니다. |

인증을 완료하려면 **[!UICONTROL 로그인]**&#x200B;을 선택하세요.

**[!UICONTROL WIF]**&#x200B;을(를) 선택하는 경우 **not**&#x200B;은(는) 로그인 정보를 제공해야 합니다. 그러나 **클라이언트 라이브러리 구성을**&#x200B;[!UICONTROL &#x200B;구성 파일 경로&#x200B;]&#x200B;**(으)로 추가해야**&#x200B;합니다. 클라이언트 라이브러리 구성에 대한 자세한 내용은 [Google BigQuery(Workload Identity Federation) 구성 섹션](#wif-configuration)을 참조하십시오.

로그인 세부 정보를 입력한 후 다음 세부 정보를 추가할 수 있습니다.

| 필드 | 설명 |
| ----- | ----------- |
| 프로젝트 | 프로젝트의 ID입니다. 자세한 내용은 [Google Cloud 프로젝트 설명서](https://cloud.google.com/resource-manager/docs/creating-managing-projects){target="_blank"}를 참조하십시오. |
| 데이터 세트 | 데이터 세트의 이름입니다. 자세한 내용은 [Google Cloud 데이터 세트 설명서](https://cloud.google.com/bigquery/docs/datasets-intro){target="_blank"}를 참조하십시오. |
| 구성 파일 경로 | 서버에 대한 구성 파일입니다. `json`개의 파일만 지원됩니다. |
| Google 버킷 위치 | Google 버킷의 위치입니다. 컴포지션에서 **차원 변경** 활동을 사용하는 경우에만 이 필드를 추가해야 합니다. 자세한 내용은 [Google Cloud 버킷 위치 설명서](https://docs.cloud.google.com/storage/docs/locations){target="_blank"}를 참조하십시오. |
| REST API 커넥터 사용 | REST API 커넥터를 사용할 수 있도록 하는 토글. 이 옵션은 기본 인증을 사용하는 경우 **전용**&#x200B;입니다. |
| 옵션 | 연결에 대한 추가 옵션. 다음 표에는 사용 가능한 옵션이 나열되어 있습니다. |

Google BigQuery의 경우 다음과 같은 추가 옵션을 설정할 수 있습니다.

| 옵션 | 설명 |
| ------- | ----------- |
| ProxyType | BigQuery에 연결하는 데 사용되는 프록시 유형입니다. 지원되는 값은 `HTTP`, `http_no_tunnel`, `socks4` 및 `socks5`입니다. |
| ProxyHost | 프록시에 연결할 수 있는 호스트 이름 또는 IP 주소입니다. |
| ProxyUid | 프록시가 실행 중인 포트 번호입니다. |
| ProxyPwd | 프록시 암호. |
| bgpath | **참고:** **일괄 로드 도구**(Cloud SDK)에만 적용됩니다. <br/><br/> 서버의 Cloud SDK bin 디렉토리 경로입니다. `google-cloud-sdk` 디렉터리를 다른 위치로 이동했거나 PATH 변수를 사용하지 않으려면 이 설정만 하면 됩니다. |
| GCloudConfigName | **참고:** 버전 7.3.4 이상의 **일괄 로드 도구**(Cloud SDK)에만 적용됩니다. <br/><br/> 데이터 로드를 위한 매개 변수를 저장하는 구성의 이름입니다. 기본적으로 이 값은 `accfda`입니다. |
| GCloudDefaultConfigName | **참고:** 버전 7.3.4 이상의 **일괄 로드 도구**(Cloud SDK)에만 적용됩니다. <br/><br/> 데이터 로드를 위한 기본 구성을 다시 만들기 위한 임시 구성의 이름입니다. 기본적으로 이 값은 `default`입니다. |
| GCloudRecreateConfig | **참고:** 버전 7.3.4 이상의 **일괄 로드 도구**(Cloud SDK)에만 적용됩니다. <br/><br/> 벌크 로드 메커니즘이 Google Cloud SDK 구성을 자동으로 다시 생성, 삭제 또는 수정해야 하는지 여부를 결정할 수 있는 부울 값입니다. 이 값을 `false`(으)로 설정하면 대량 로드 메커니즘이 컴퓨터의 기존 구성을 사용하여 데이터를 로드합니다. 이 값을 `true`(으)로 설정하면 구성이 올바르게 설정되었는지 확인하십시오. 그렇지 않으면 `No active configuration found. Please either create it manually or remove the GCloudRecreateConfig option` 오류가 나타나고 로딩 메커니즘이 기본 로딩 메커니즘으로 되돌아갑니다. |
| **restEndpoint** | Api 프록시의 종단점입니다. Api 프록시와 함께 REST-API 커넥터를 사용하는 경우에만 사용하면 됩니다. API 프록시를 사용하는 경우 **REST API 커넥터 사용** 설정을 사용하도록 설정하십시오. 설정에 대한 자세한 내용은 [Google BigQuery Api 게이트웨이 지원 섹션](#apigee)을 참조하세요. |

>[!TAB Microsoft 패브릭]

Microsoft Fabric 을 선택한 후 다음 세부 사항을 추가할 수 있습니다.

| 필드 | 설명 |
| ----- | ----------- |
| 서버 | Microsoft 패브릭 서버의 URL입니다. |
| 애플리케이션 ID | Microsoft Fabric에 대한 애플리케이션 ID. 응용 프로그램 ID에 대한 자세한 내용은 응용 프로그램 설정의 [Microsoft Fabric 설명서](https://learn.microsoft.com/en-us/fabric/workload-development-kit/create-entra-id-app){target="_blank"}를 참조하십시오. |
| 클라이언트 암호 | 애플리케이션의 클라이언트 암호입니다. 클라이언트 암호에 대한 자세한 내용은 응용 프로그램 설치[&#128279;](https://learn.microsoft.com/en-us/fabric/workload-development-kit/create-entra-id-app#step-8-generate-a-secret-for-your-application){target="_blank"}의 Microsoft Fabric 설명서를 참조하십시오. |
| 옵션 | 연결에 대한 추가 옵션. 다음 표에는 사용 가능한 옵션이 나열되어 있습니다. |

Microsoft Fabric의 경우 다음과 같은 추가 옵션을 설정할 수 있습니다.

| 옵션 | 설명 |
| ------ | ----------- |
| 인증 | 커넥터에서 사용하는 인증 유형입니다. 지원되는 값은 `ActiveDirectoryMSI`입니다. 자세한 내용은 웨어하우스 연결에 대한 [Microsoft 문서](https://learn.microsoft.com/en-us/fabric/data-warehouse/connectivity){target="_blank"}를 참조하십시오. |

>[!TAB Oracle]

>[!NOTE]
>
>Federated Audience Composition은 버전 11g 이상에서 Oracle 데이터베이스를 사용하고, AWS, Azure, Exadata 또는 사설 클라우드에서 호스팅되는 페더레이션 연결 설정을 지원합니다(외부 네트워크에서 액세스할 수 있는 경우). Oracle 데이터베이스 설정과 관련된 추가 쿼리가 있거나 Oracle에 대한 보안 연결을 만들어야 하는 경우 Adobe 고객 지원 센터 담당자에게 문의하십시오.

Oracle을 선택한 후 다음 세부 정보를 추가할 수 있습니다.

| 필드 | 설명 |
| ----- | ----------- |
| 서버 | Oracle 서버의 URL입니다. |
| 계정 | 계정의 사용자 이름입니다. |
| 암호 | 계정의 암호입니다. |

>[!TAB Snowflake]

>[!NOTE]
>
>비공개 링크를 통한 외부 Snowflake 데이터 웨어하우스에 대한 보안 액세스가 지원됩니다. Snowflake 계정은 AWS(Amazon Web Services) 또는 Azure에서 호스팅되어야 하고 페더레이션된 대상자 컴포지션 환경과 동일한 지역에 있어야 합니다. Snowflake 계정에 대한 보안 액세스를 설정하는 데 도움이 필요한 경우 Adobe 담당자에게 문의하십시오.

Snowflake을 선택한 후 Federated Audience Composition에 연결할 때 사용할 인증 방법을 선택할 수 있습니다.

**[!UICONTROL 기본 인증]**&#x200B;을 선택하면 다음 로그인 정보를 추가할 수 있습니다.

| 필드 | 설명 |
| ----- | ----------- |
| 서버 | 서버 이름입니다. |
| 사용자 | 계정의 사용자 이름입니다. |
| 암호 | 계정 암호입니다. |

**[!UICONTROL 키 쌍 인증]**&#x200B;을 선택하면 다음 로그인 정보를 추가할 수 있습니다.

| 필드 | 설명 |
| ----- | ----------- |
| 서버 | 서버 이름입니다. |
| 사용자 | 계정의 사용자 이름입니다. |
| 비공개 키 | 계정의 개인 키. `.pem`개의 파일만 지원됩니다. |
| 암호 | (선택 사항) 계정 암호입니다. |

**[!UICONTROL OAuth2 인증 코드]**&#x200B;을(를) 선택하는 경우 다음 로그인 정보를 추가할 수 있습니다.

>[!NOTE]
>
>OAuth 2.0을 사용하여 Snowflake에 연결하기 전에 Snowflake OAuth 통합 개체에서 리디렉션 URL을 구성해야 합니다. Snowflake OAuth 통합 구성에 리디렉션 URL `https://fac-oauth.adobe.io/oauth`을(를) 추가합니다.

| 필드 | 설명 |
| ----- | ----------- |
| 서버 | 서버 이름입니다. |
| 클라이언트 ID | Snowflake 프로젝트의 클라이언트 ID. 이 필드는 프로젝트의 사용자 이름처럼 작동합니다. |
| 클라이언트 시크릿 | Snowflake 프로젝트의 클라이언트 암호입니다. 이 필드는 프로젝트의 암호처럼 작동합니다. |

인증을 완료하려면 **[!UICONTROL 로그인]**&#x200B;을 선택하세요.

로그인 세부 정보를 입력한 후 다음 세부 정보를 추가할 수 있습니다.

| 필드 | 설명 |
| ----- | ----------- |
| 데이터베이스 | 데이터베이스의 이름입니다. 서버 이름에 이 필드를 지정하면 이 필드를 비워 둘 수 있습니다. |
| 작업 스키마 | 작업 테이블에 사용할 데이터베이스 스키마의 이름입니다. <br/><br/>**참고:** 이 스키마에 연결하는 데 필요한 권한이 있으면 임시 데이터 처리에 사용되는 스키마를 포함하여 데이터베이스에서 **any** 스키마를 사용할 수 있습니다. 그러나 **반드시**&#x200B;은(는) 동일한 데이터베이스를 사용하여 여러 샌드박스를 연결할 때 고유한 작업 스키마를 사용합니다. |
| 비공개 키 | Snowflake 계정의 Base64로 인코딩된 개인 키. 암호화되거나 암호화되지 않은 개인 키를 생성할 수 있습니다. 암호화된 개인 키를 사용하는 경우 Experience Platform에 대해 인증할 때 개인 키 암호도 제공해야 합니다. 자세한 내용은 [Snowflake 개인 키 검색](https://experienceleague.adobe.com/en/docs/experience-platform/sources/connectors/databases/snowflake)에 대한 안내서를 참조하십시오. |
| 비공개 키 암호문구 | 개인 키 암호는 암호화된 개인 키로 인증할 때 사용해야 하는 추가 보안 계층입니다. 암호화되지 않은 개인 키를 사용하는 경우에는 암호를 제공할 필요가 없습니다. |
| 옵션 | 연결에 대한 추가 옵션. 다음 표에는 사용 가능한 옵션이 나열되어 있습니다. |

Snowflake의 경우 다음과 같은 추가 옵션을 설정할 수 있습니다.

| 옵션 | 설명 |
| ------- | ----------- |
| workschema | 작업 테이블에 사용할 데이터베이스 스키마의 이름입니다. |
| TimeZoneName | 사용할 표준 시간대의 이름입니다. 이 값은 `TIMEZONE` 세션 매개 변수를 나타냅니다. 기본적으로 시스템 시간대가 사용됩니다. 시간대에 대한 자세한 내용은 [시간대에 대한 Snowflake 설명서](https://docs.snowflake.com/en/sql-reference/parameters#timezone){target="_blank"}를 참조하세요. |
| WeekStart | 한 주를 시작하고 싶은 요일. 이 값은 `WEEK_START` 세션 매개 변수를 나타냅니다. 주 시작에 대한 자세한 내용은 주 시작 매개 변수에 대한 [Snowflake 설명서](https://docs.snowflake.com/en/sql-reference/parameters#week-start){target="_blank"}를 참조하세요. |
| UseCachedResult | Snowflake의 캐시된 결과가 사용될지 여부를 결정하는 부울입니다. 이 값은 `USE_CACHED_RESULTS` 세션 매개 변수를 나타냅니다. 기본적으로 이 값은 true로 설정됩니다. 이 매개 변수에 대한 자세한 내용은 [지속적인 결과에 대한 Snowflake 설명서](https://docs.snowflake.com/en/user-guide/querying-persisted-results){target="_blank"}를 참조하십시오. |
| bulkThreads | Snowflake의 벌크 로더에 사용할 스레드 수입니다. 스레드가 추가될수록 더 큰 벌크 로드에 대해 성능이 향상됩니다. 기본적으로 이 값은 1로 설정됩니다. |
| chunkSize | 각 벌크 로더의 청크에 대한 파일 크기입니다. 더 많은 스레드와 동시에 사용할 경우 벌크 로드 성능을 향상시킬 수 있습니다. 기본적으로 이 값은 128MB로 설정됩니다. 청크 크기에 대한 자세한 내용은 데이터 파일 준비에 대한 [Snowflake 설명서](https://docs.snowflake.com/en/user-guide/data-load-considerations-prepare){target="_blank"}를 참조하세요. |
| StageName | 사전 프로비저닝된 내부 스테이징 환경의 이름입니다. 새 임시 단계를 만드는 대신 벌크 로드에 사용할 수 있습니다. |

>[!TAB Teradata]

>[!NOTE]
>
>Teradata에 연결하려면 **데이터베이스 드라이버를 설치하는 등 다양한 필수 구성 요소를 완료해야** 합니다. 자세한 내용은 Adobe 고객 지원 센터 담당자에게 문의하십시오.

Teradata을 선택한 후 다음 세부 정보를 추가할 수 있습니다.

| 필드 | 설명 |
| ----- | ----------- |
| 서버 | Teradata 서버의 URL입니다. |
| 계정 | 데이터베이스가 ODBC(Open Database Connectivity) 세션에 사용하는 사용자 이름입니다. |
| 암호 | ODBC 세션에 연결하는 데 사용하는 암호입니다. |
| 데이터베이스 | 데이터베이스의 이름입니다. |
| 옵션 | 연결에 대한 추가 옵션. Teradata의 경우 나열된 두 옵션 모두 **필수**&#x200B;입니다. 다음 표에는 사용 가능한 옵션이 나열되어 있습니다. |

Teradata의 경우 다음과 같은 추가 옵션을 설정할 수 있습니다.

| 옵션 | 설명 |
| ------- | ----------- |
| `workTableSchema` | 작업 테이블에 대한 스키마의 이름입니다. |
| `ODBCLib` | Teradata을 다른 ODBC와 혼합할 때 사용할 수 있는 시스템의 ODBC 라이브러리의 위치입니다. |

>[!TAB Vertica Analytics]

Vertica Analytics을 선택한 후 다음 세부 정보를 추가할 수 있습니다.

| 필드 | 설명 |
| ----- | ----------- |
| 서버 | Vertica Analytics 서버의 URL입니다. |
| 계정 | 계정의 사용자 이름입니다. |
| 암호 | 계정의 암호입니다. |
| 데이터베이스 | 데이터베이스의 이름입니다. 서버 이름에 이 필드를 지정하면 이 필드를 비워 둘 수 있습니다. |
| 작업 스키마 | 작업 테이블에 사용할 데이터베이스 스키마의 이름입니다. <br/><br/>**참고:** 이 스키마에 연결하는 데 필요한 권한이 있으면 임시 데이터 처리에 사용되는 스키마를 포함하여 데이터베이스에서 **any** 스키마를 사용할 수 있습니다. 그러나 **반드시**&#x200B;은(는) 동일한 데이터베이스를 사용하여 여러 샌드박스를 연결할 때 고유한 작업 스키마를 사용합니다. |
| 옵션 | 연결에 대한 추가 옵션. 다음 표에는 사용 가능한 옵션이 나열되어 있습니다. |

Vertica Analytics의 경우 다음과 같은 추가 옵션을 설정할 수 있습니다.

| 옵션 | 설명 |
| ------- | ----------- |
| TimeZoneName | 사용할 표준 시간대의 이름입니다. 이 값은 `TIMEZONE` 세션 매개 변수를 나타냅니다. 시간대에 대한 자세한 내용은 [시간대에 대한 Vertica Analytics 설명서](https://docs.vertica.com/24.1.x/en/admin/configuring-db/config-procedure/using-time-zones-with/){target="_blank"}를 참조하세요. |

>[!ENDTABS]

연결의 세부 정보를 추가한 후 다음의 추가 설정을 참고하십시오.

>[!NOTE]
>
>지정된 데이터베이스에 대해 Federated Audience Composition을 사용하려면 해당 데이터베이스와 연결된 IP 주소의 **모두**&#x200B;를 허용 목록 해야 합니다.

| 설정 | 세부 사항 |
| -------- | ------- |
| 연결 활성화 | 연결을 자동으로 활성화할지 여부를 결정하는 부울 토글 |
| 서버 IP | 데이터베이스에 연결하기 위해 허용 목록에추가된으로 제공되어야 하는 IP 주소를 표시하는 팝오버입니다. |
| 연결 테스트 | 구성 세부 사항을 확인할 수 있습니다. |

이제 **[!UICONTROL 원본에 연결]**&#x200B;을 선택하여 데이터베이스 연결에 대한 스키마 세부 정보를 설정할 수 있습니다.

## 스키마 선택 {#schema-selection}

**[!UICONTROL 스키마 선택]** 페이지가 나타납니다. 이 페이지에서는 통합 데이터베이스 연결에 대한 스키마를 정의할 수 있습니다.

![데이터 추가 화면에서 테이블 추가 단추가 강조 표시됩니다.](/help/data-modelling/assets/integrated/select-add-table.png)

스키마 세부 정보 설정에 대한 자세한 내용은 [스키마 안내서](/help/data-modelling/schemas-integrated.md)를 참조하십시오.

스키마를 선택한 후 계속하려면 **[!UICONTROL 다음]**&#x200B;을(를) 선택하십시오.

## 검토 {#review}

**[!UICONTROL 검토]** 페이지가 나타납니다. 이 페이지에서는 통합 데이터베이스 연결의 세부 정보를 검토할 수 있습니다. 세부 정보가 올바른 경우 **[!UICONTROL 완료]**&#x200B;를 선택하여 연결을 만드십시오.

![검토 페이지가 표시됩니다. 이 페이지에는 연결 세부 정보 및 스키마 정보가 표시됩니다.](/help/connections/assets/integrated/review.png)

연결이 만들어집니다. **[!UICONTROL 스키마 보기]** 또는 **[!UICONTROL 관계 만들기]**&#x200B;를 묻는 팝업이 나타납니다. **[!UICONTROL 스키마 보기]**&#x200B;를 선택하면 [스키마 찾아보기](/help/data-modelling/schemas-integrated.md#edit-a-schema) 페이지가 나타납니다. **[!UICONTROL 관계 만들기]**&#x200B;를 선택하면 [엔터티 다이어그램](/help/data-modelling/schemas-integrated.md#edit-relationships) 페이지가 나타납니다.

## 연결 편집 {#edit-connection}

소스 연결에 대한 로그인 세부 정보를 편집해야 하는 경우 **[!UICONTROL 소스]**, **[!UICONTROL 계정]**&#x200B;을 차례로 선택하십시오.

![계정 단추가 강조 표시되어 원본 계정 찾아보기 페이지를 표시합니다.](/help/connections/assets/integrated/select-accounts.png)

소스 커넥터 찾아보기 페이지가 나타납니다. 업데이트할 원본 커넥터를 찾은 다음 ![세 점](/help/assets/icons/more.png)을 선택한 다음 **[!UICONTROL 세부 정보 편집]**&#x200B;을 선택합니다.

![세부 정보 편집 단추가 강조 표시됩니다.](/help/connections/assets/integrated/select-edit-details.png)

**[!UICONTROL 계정 세부 정보 편집]** 팝오버가 나타납니다. 이 팝오버에서는 통합 데이터베이스 소스 연결의 세부 정보를 업데이트할 수 있습니다.

![계정 세부 정보 편집 팝오버가 표시됩니다.](/help/connections/assets/integrated/edit-account-details.png)

## 부록 {#appendix}

다음 부록에서는 외부 계정 측에서 연결을 설정하는 방법에 대해 설명합니다.

### Google BigQuery(워크로드 ID 페더레이션) 구성 {#wif-configuration}

Google Cloud Platform 설정을 구성하려면 먼저 다음 값이 필요합니다.

- AWS 계정 ID
  - 이 값을 얻으려면 Adobe 담당자에게 문의하십시오.
- AWS IAM 역할 이름
  - AWS IAM 역할 이름이 다음 형식을 따릅니다. `arn:aws:iam::<ADOBE_AWS_ACCOUNT_ID>:role/fac-<CUSTOMER_IMS_ORG_ID>`

Google Cloud Console의 **IAM 및 관리 섹션**&#x200B;에서 **워크로드 ID 풀**&#x200B;을 만듭니다. 이를 통해 외부 ID를 구성하고 관리할 수 있습니다.

ID 공급자를 만들려면 **공급자 추가**&#x200B;를 선택하십시오. 공급자에 대한 관련 메타데이터를 제공함으로써 Google Cloud의 ID 공급자와 작업자 ID 풀 간의 단방향 트러스트를 구성합니다.

![공급자 추가 단추가 Google Cloud에서 강조 표시됩니다.](/help/connections/assets/home/select-add-provider.png)

공급자를 만들 때 다음 정보를 제공해야 합니다.

| 필드 | 설명 |
| ----- | ----------- |
| 이름 | 작업 로드 ID 풀 공급자의 이름입니다. |
| ID | 공급자에 대한 ID가 자동으로 생성됩니다. |
| AWS 계정 ID | 이전에 제공한 AWS 계정 ID입니다. |
| 활성화된 공급자 | 공급자의 활성화 여부를 결정하는 부울입니다. |
| 속성 매핑 | 역할과 일치하는 매핑입니다. 이 정보는 이미 존재합니다. |

공급자를 만든 후 작업 로드 ID 풀 ID가 서비스 계정을 가장하도록 하는 IAM 정책을 만들어야 합니다. 서비스 계정에 대한 액세스 권한 부여 대화 상자를 열려면 **액세스 권한 부여**&#x200B;를 선택하십시오.

대화 상자에서 **서비스 계정 가장을 사용하여 액세스 권한 부여**&#x200B;를 선택합니다. **보안 주체 선택** 섹션 내에서 특성 매핑을 만들어야 합니다.

**aws_role**&#x200B;을(를) 선택하고 `arn:aws:sts::AWSAccountID:assumed-role/AWSRoleName`을(를) 값으로 추가하여 `AWSAccountID` 및 `AWSRoleName`을(를) 이전에 제공된 값으로 대체하십시오.

![액세스 권한 부여 대화 상자가 표시됩니다.](/help/connections/assets/home/aws-role.png)

서비스 계정에 대한 액세스 권한을 부여한 후 클라이언트 라이브러리 구성을 다운로드합니다.

![라이브러리 구성을 다운로드할 위치가 표시됩니다.](/help/connections/assets/home/download-config.png)

이제 클라이언트 라이브러리 구성을 다운로드한 후 Federated Audience Configuration으로 WIF 연결을 설정할 수 있습니다.

### Google BigQuery [!DNL Apigee] 게이트웨이 지원 {#apigee}

Google Cloud의 기본 API 관리 플랫폼인 [!DNL Apigee]을(를) 사용하여 Google BigQuery에 대한 API 호출을 프록시할 수 있습니다.

먼저 [!DNL Apigee] UI 내에서 프록시를 만들어야 합니다. Google Cloud에서 **Api**, **프록시 개발**, **API 프록시**, **만들기**&#x200B;로 이동하여 **프록시 만들기** 패널을 표시합니다. 패널에서 다음 세부 정보를 입력할 수 있습니다.

![Apigee 프록시 만들기 화면이 표시됩니다.](/help/connections/assets/home/create-proxy-apigee.png)

| 세부 사항 | 설명 |
| ------- | ----------- |
| 프록시 템플릿 | 만들려는 프록시 유형입니다. 이 사용 사례의 경우 **역방향 프록시(가장 일반적)**&#x200B;을(를) 선택해야 합니다. |
| 프록시 이름 | 프록시의 이름입니다. 이 값은 **only**&#x200B;에 영숫자, 대시(`-`) 또는 밑줄(`_`)을 포함할 수 있습니다. |
| 기본 경로 | API 프록시의 호스트 주소를 표시하는 URI 조각입니다. 이 기본 경로는 프록시 이름을 기반으로 하며 **must**&#x200B;은(는) 고유해야 합니다. |
| 설명 | API 프록시에 대한 선택적 설명입니다. |
| 대상 | API 프록시가 호출하는 백엔드 서비스의 URL(HTTP 또는 HTTPS 포함)입니다. |

Federated Audience Composition의 경우, Google BigQuery 커넥터가 사용하는 **each** 엔드포인트에 대한 프록시 엔드포인트 규칙을 아래 나열된 대로 만듭니다.

| 기본 경로 | 대상 엔드포인트 | 설명 |
| --------- | --------------- | ----------- |
| `/bigquery` | `https://bigquery.googleapis.com/bigquery` | Google BigQuery의 기본 종단점입니다. 이 끝점은 쿼리 및 목록 테이블과 같은 데이터를 가져오는 데 사용됩니다. |
| `/token` | `https://oauth2.googleapis.com/token` | 이 끝점은 서비스 계정 인증에 사용됩니다. |
| `/storage` | `https://storage.googleapis.com/storage` | 이 저장소 끝점은 임시 대량 로드 파일을 삭제하는 데 사용됩니다. |
| `/upload` | `https://storage.googleapis.com/upload` | 이 저장소 끝점은 파일의 대량 로드에 사용됩니다. |
| `/v1/token` | `https://sts.googleapis.com/v1/token` | 이 끝점은 WIF(Workload Identity Federation) 흐름에서 토큰을 가져오는 데 사용됩니다. |
| `/v1/projects` | `https://iamcredentials.googleapis.com/v1/projects` | 이 끝점은 WIF(Workload Identity Federation) 흐름의 서비스 계정을 가장하는 데 사용됩니다. |

프록시를 만든 후에는 이를 사용하여 Federated Audience Composition과 연결하는 것이 좋습니다. 프록시를 배포하고 나면 **관리자** 섹션 내에서 **환경**, **그룹**&#x200B;을 차례로 선택하면 **호스트 이름**&#x200B;에 나열된 프록시의 전체 URL을 찾을 수 있습니다.
