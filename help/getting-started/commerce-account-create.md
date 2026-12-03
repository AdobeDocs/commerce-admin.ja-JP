---
title: Commerce アカウントの作成とアクセス
description: '[!DNL Commerce] アカウントを作成し、Adobe IDでログインし、MAGE IDをリンクし、パスワードをリセットし、信頼できるユーザーとアカウントアクセスを共有する方法について説明します。'
badgePaas: label="PaaSのみ" type="Informative" url="https://experienceleague.adobe.com/ja/docs/commerce/user-guides/product-solutions" tooltip="Adobe Commerce on Cloud プロジェクト（Adobeで管理されるPaaS インフラストラクチャ）とオンプレミス プロジェクトにのみ適用されます。"
exl-id: 45f938c8-9bd9-4bd3-ac12-cce722a61e03
feature: User Account
TQID: 'https://experienceleague.adobe.com/yLnMGRFDtzHhx0bEg5QhKJWc2cr-psvuq9RMEhbHX0s'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
feature_v2:
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
  - id: 4560f5f5-d00c-5b5d-b61b-369d85ef7a26
    internal-label: User Account
subfeature_v2:
  - id: d41d3a54-9721-475c-abd6-295bebfba9e4
    internal-label: Login credentials and URLs
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 456a5854b8cd7af3f29c1b2458f4d965ae44fa32
workflow-type: tm+mt
source-wordcount: '1779'
ht-degree: 0%
---
# [!DNL Commerce] アカウントを作成してアクセスする

クラウドインフラストラクチャまたはオンプレミスにデプロイされたAdobe Commerce プロジェクトの場合、[!DNL Commerce] アカウントがAdobe Commerce サービスを管理するための中心的なアクセスポイントとなります。 アカウントダッシュボードから、サブスクリプションの表示、[!DNL Commerce] サービス API キーの管理、過去の請求情報の確認、組織内の他のユーザーとの共同作業を行うことができます。

[!DNL Commerce] アカウントにアクセスする際には、次の2つの識別子が含まれます。

- Adobe ID: [!DNL Commerce] アカウントへのログインに使用するログイン。
- MAGE ID: [!DNL Commerce] アカウントとその使用権限の識別子。 これは、アカウントが作成され、Adobe IDにリンクされたときに生成されます。

このトピックでは、次のことについて解説します。

- [!DNL Commerce] アカウントを作成し、ログインしてパスワードをリセットします。
- 一般的な状況では、[Adobe IDとMAGE IDのシナリオ &#x200B;](#adobe-id-and-mage-id-scenarios)について説明します。
- [!DNL Commerce]組織の検索方法など、[&#x200B; アカウントの所有権とライセンス &#x200B;](#account-ownership-and-licenses)がアクセスとサポートの使用権限にどのような影響を与えるかを確認します。
- アカウントへのアクセス権を共有します。

最初のサポートケース [&#128279;](https://experienceleague.adobe.com/ja/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#support-case)を送信するか、特定のストアフロント以外でAdobe Commerce リレーションシップを管理するには、まず[!DNL Commerce] アカウントを作成またはアクセスします。

[[!DNL Commerce]  アカウントのログインページ &#x200B;](https://account.magento.com/customer/account/login)で[!DNL Commerce] アカウントにアクセスします。 利用可能な情報やサービスは、アカウントの所有権、権限、組織の権限によって異なります。

例えば、[!DNL Commerce] サービスをSaaS データスペースに接続するために必要な[!DNL Commerce] サービス API キーを生成できるのは、[&#x200B; ライセンス所有者](#account-ownership-and-licenses)のみです。 デフォルトでは、各プロジェクトには1つの実稼動と2つのテストデータスペースが含まれています。 共有ユーザーは、ライセンス所有者に代わってキーを生成することはできません。 ライセンス所有者は、必要に応じて開発チームとキーを共有できます。

次のスクリーンショットは、アカウントダッシュボードを示しています。

![お客様の[!DNL Commerce] アカウント &#x200B;](./assets/home-acct.png){width="700"}

>[!NOTE]
>
>[!DNL Commerce] アカウントは、現在の請求記録へのアクセスを提供しなくなりました。 [!UICONTROL Billing History] セクションには、Adobeが請求を別のシステムに移行する前に作成された古い請求書のみが表示されます。 2024年12月以降に発行された請求書については、カスタマーサクセスマネージャー（CSM）にお問い合わせください。 これらの請求書は、[!DNL Commerce] アカウントページでは利用できません。

[!DNL Commerce] アカウントのログインは、ストア管理者のログインとは別です。 通常、それぞれに異なる資格情報を使用し、各システムへのアクセスは個別に管理されます。 Adobe IDを使用してストア管理者にもログインするには、[!DNL Commerce]*の* IMS統合ガイドの[Adobe IDとの [!DNL Commerce] 管理者統合の設定](/help/getting-started/adobe-ims-config.md)を参照してください。

## [!DNL Commerce] アカウントを作成 {#create-a-commerce-account}

誰でも無料の[!DNL Commerce] アカウントを作成できます。 使用する電子メールアドレスは、1つの[!DNL Commerce] アカウントにのみ関連付けることができます。

>[!NOTE]
>
>Adobe IDを使用して[!DNL Commerce] アカウントを作成し、アクセスします。
>
>- [!DNL Commerce] アカウントをお持ちでない場合は、サインアッププロセス中にアカウントを作成できます。
>- 既に[!DNL Commerce] アカウントをお持ちだが、Adobe IDをお持ちでない場合は、[&#x200B; アカウントに [!DNL Commerce]  ログイン &#x200B;](#sign-in-to-your-commerce-account)を参照してください。

1. [[!DNL Commerce]  アカウントのログインページ &#x200B;](https://account.magento.com/customer/account/login/)に移動します。

1. **[!UICONTROL Sign in with Adobe ID]**&#x200B;をクリックします。

1. Adobe IDをお持ちでない場合は、**[!UICONTROL Create an account]**&#x200B;をクリックしてください。 それ以外は、最後のステップにスキップします。

   ![&#x200B; アカウントリンクを作成](./assets/account-create-link.png){width="700"}

1. 登録フォームに記入してください。

   ![&#x200B; アカウント情報](./assets/account-create.png){width="700"}

1. **[!UICONTROL Create account]**&#x200B;をクリックします。

1. メールアドレスに送信された確認コードを入力してください。

   ![確認コードを入力](./assets/verification-code.png){width="700"}

1. Adobe IDの作成と検証が完了したら、[[!DNL Commerce]  アカウントのログインページ &#x200B;](https://account.magento.com/customer/account/login)に戻ります。

   MAGE IDが生成され、Adobe IDに自動的にリンクされます。

>[!NOTE]
>
>アカウントを作成した後、Adobeでは、Adobe IDに[2段階認証を設定することをお勧めします](https://helpx.adobe.com/jp/account/individual/sign-in-and-security/security-and-recovery/set-up-two-step-verification.html)。

## [!DNL Commerce] アカウントにログイン {#sign-in-to-your-commerce-account}

お客様の[!DNL Commerce] アカウントにアクセスするには、Adobe IDが必要です。 2022年8月以降ログインしていない古いMAGE ID アカウントを持つユーザーは、同じ電子メールアドレスを使用してサインインプロセス中にAdobe IDを作成する必要があります。

1. [[!DNL Commerce]  アカウントのログインページ &#x200B;](https://account.magento.com/customer/account/login/)に移動します。

1. **[!UICONTROL Sign in with Adobe ID]**&#x200B;をクリックします。

   ![Adobe ログイン画面でログイン &#x200B;](./assets/sign-in-with-adobe.png){width="700"}

1. メールアドレスを入力し、**[!UICONTROL Continue]**&#x200B;をクリックします。

1. ログインを完了するには、プロンプトに従います。

   [!DNL Commerce] アカウントダッシュボードが開きます。

## パスワードのリセット

Adobe IDのパスワードをリセットします。

1. [[!DNL Commerce]  アカウントのログインページ &#x200B;](https://account.magento.com/customer/account/login/)に移動します。

1. **[!UICONTROL Sign in with Adobe ID]**&#x200B;をクリックします。

1. **[!UICONTROL Get help signing in]**&#x200B;をクリックします。

   ![&#x200B; ログインに関するヘルプを受ける](./assets/sign-in-get-help.png){width="700"}

1. **[!UICONTROL Reset your password]**&#x200B;をクリックします。

   ![&#x200B; パスワードを変更](./assets/change-password.png){width="700"}

1. メールアドレスを入力してください。

1. **[!UICONTROL Continue]**&#x200B;をクリックします。

   リセットを完了するには、プロンプトに従います。

## Adobe IDとMAGE IDのシナリオ {#adobe-id-and-mage-id-scenarios}

従来の[!DNL Commerce] アカウントは、Magento アカウントとも呼ばれ、MAGE IDとその使用権限を保持するアカウントです。 [[!DNL Commerce]  アカウントのログインページ &#x200B;](https://account.magento.com/customer/account/login)から管理し、MAGE IDにリンクされているAdobe IDでログインします。 クラウドプロジェクトへのアクセスとは別のものです。

次の表に、それぞれの状況におけるAdobe IDとMAGE IDの使用方法と、その後の処理を示します。

| シナリオ | 何が起こっているのか | Adobe IDの用途 | MAGE ID / [!DNL Commerce] アカウントに対する操作 | 成果 |
| --- | --- | --- | --- | --- |
| Adobeおよび[!DNL Commerce]の新機能 | Adobe IDなし、MAGE IDなし | [[!DNL Commerce]  アカウントのログインページ &#x200B;](https://account.magento.com/customer/account/login)へのログイン時にプロンプトが表示されたら、Adobe IDを作成します。 | Adobe IDを作成したら、再度ログインします。 | [!DNL Commerce] アカウントが作成され、MAGE IDが生成され、Adobe IDにリンクされます |
| はAdobe IDですが、まだMAGE IDがありません | 他のAdobe製品のみを使用しているか、[!DNL Commerce] アカウントのログインページからログインしたことがありません。 | Adobe IDで[Adobe Commerce アカウント &#x200B;](https://account.magento.com/customer/account/login)にログインします。 | 最初に正常にサインインすると、[!DNL Commerce] アカウントとMAGE IDが作成されます | MAGE IDは自動的に作成され、リンクされます |
| 古いMAGE IDを持つレガシー[!DNL Commerce]のお客様 | 過去のMAGE IDがあるが、Adobe IDがない | 既存のMAGE IDと同じ電子メールを使用して、<https://account.adobe.com>にAdobe IDを作成します | **[!UICONTROL Sign in with Adobe ID]**&#x200B;を使用して[[!DNL Commerce]  アカウントのログインページ &#x200B;](https://account.magento.com/customer/account/login)にログインします | 既存のMAGE IDは、新しいAdobe IDにリンクされています |
| 新しい所有者またはメールアドレスへのアカウント転送 | 適切なパスは、現在の所有者と新しい所有者が既にAdobe IDとMAGE IDを持っているかどうかに応じて異なります | [Adobe Commerce アカウントの転送](commerce-account-transfer.md)で転送タイプを特定します。 一部の転送パスでは、一時的な電子メールアドレスが使用されます。 | Adobe IDの電子メールの変更が完了すると、新しいオーナーがサポートリクエストを送信して、サポートレコードを更新できるようにします。 | 新しい所有者には[!DNL Commerce] アカウントがあります。 クラウドプロジェクトの所有権は変更されません。 |
| クラウドプロジェクトログインのみを使用（accounts.magento.cloud） | クラウドプロジェクトにアクセスできますが、従来の[!DNL Commerce] アカウントにはアクセスできません。 | クラウドプロジェクトにAdobe IDを引き続き使用する | Marketplace/ライセンスが必要な場合は、同じAdobe IDを使用して[[!DNL Commerce]  アカウントのログインページ &#x200B;](https://account.magento.com/customer/account/login)でもログインします。 | 従来の[!DNL Commerce] アカウントとMAGE IDが作成され、Adobe IDにリンクされます。 クラウドプロジェクトへのアクセスは引き続き分離されます。 accounts.magento.cloudとMagento.com ログインを接続するには、[&#x200B; リンク Magento.comとaccounts.magento.cloud アカウントのログイン &#x200B;](https://experienceleague.adobe.com/ja/docs/commerce-knowledge-base/kb/faq/linking-magento-com-and-accounts-magento-cloud-account-logins)を参照してください。 |

[!DNL Commerce]の使用権限を想定しているがMAGE IDが表示されない場合は、これらの使用権限に関連付けられた電子メールアドレスを使用するAdobe IDで[[!DNL Commerce]  アカウント &#x200B;](https://account.magento.com/customer/account/login)にログインします。 MAGE IDまたは使用権限がまだ表示されない場合は、サポートまたはアカウントオーナーにお問い合わせください。

## アカウントの所有権とライセンス {#account-ownership-and-licenses}

アカウントの所有権と[!DNL Commerce] ライセンスによって、アカウントで実行できる処理と、サポートの使用権限が利用可能かどうかが決まります。

アカウントオーナーは、ライセンスオーナーとも呼ばれ、従来のCommerce アカウントとそのライセンスに関連する業務上の責任を管理します。 アカウント所有者は、共有アクセスを付与できます。

[!DNL Commerce]組織は、[!DNL Commerce] アカウントとサポートの使用権限が関連付けられているAdobe Experience League サポートのエンティティです。 [!DNL Commerce]件のサポートケースを送信または管理する際に、組織にSelectを付与します。

- アカウント所有者でない場合は、最初に[&#x200B; アカウントを作成し、 [!DNL Commerce]  アカウント &#x200B;](#create-a-commerce-account)を作成してから、アカウント所有者に[共有アクセス &#x200B;](#providing-shared-access-to-your-commerce-account)を許可するように依頼します。これにより、アカウントへのアクセスが制限されます。
- アカウント所有者が2022年8月以降ログインしていない場合は、MAGE IDと同じメールアドレスでAdobe IDを作成する必要があります。 Shared Accessを付与する前に、Adobe IDをMAGE IDにリンクする必要があります。 「[&#x200B; アカウントにログインする [!DNL Commerce] 方法](#sign-in-to-your-commerce-account)」を参照してください。
- アカウント所有者が会社を退社した場合、アカウントにアクセスできなくなった場合、またはアカウントを別のメールアドレスに転送する必要がある場合は、[&#x200B; アカウント転送プロセス &#x200B;](commerce-account-transfer.md)を使用して、所有権を新しい連絡先またはメールアドレスに移行します。
- [&#x200B; サポートケース &#x200B;](https://experienceleague.adobe.com/ja/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#support-case)の送信時に[!DNL Commerce]組織が見つからない場合は、次の点を確認してください。
  - 正しい組織を選択したことを確認します。
  - アカウントに必要なサポート資格があることを確認します。
  - 両方とも正しい場合は、サポートまたはアカウントオーナーに連絡して、アカウントと組織の関連付けを調査してください。
- ライセンスの有効期限が切れている場合、ライセンスが更新されるまでサポートの使用権限は利用できません。
- ライセンスが新しい契約で再予約された場合、または別の組織に転送された場合、新しいライセンス所有者は、Adobe IDを新しいライセンスに関連付けられたMAGE IDにリンクし、Shared Accessを再度付与する必要があります。 以前のMAGE IDからの共有アクセスは、自動的に引き継がれません。

  再予約で新しい[!DNL Commerce]組織も作成された場合、以前の組織では新しいケースを受け入れなくなったため、ユーザーは新しい組織の下でサポートケースを送信する必要があります。

## [!DNL Commerce] アカウントへのアクセスを共有 {#providing-shared-access-to-your-commerce-account}

アカウント所有者は、信頼できる従業員およびサービスプロバイダーに共有アクセス権を付与し、サポートケースの開封や追跡など、サポートやアカウント関連の機能を操作できるようにします。 共有アクセスでは、[!DNL Commerce] アカウントへのアクセスが制限されています。 所有権を転送したり、Cloud Console プロジェクトにアクセス権を付与したりすることはありません。

- アカウント所有者でない場合は、アカウント所有者に共有アクセス権の付与を依頼する前に、[&#x200B; アカウントを [!DNL Commerce] 作成してください](#create-a-commerce-account)。

- アカウント所有者が会社を退職したか、アカウントへのアクセス権を失った場合は、[&#x200B; アカウント転送プロセス &#x200B;](commerce-account-transfer.md)を使用して所有権を新しい連絡先に移動します。 アカウント所有者が共有アクセスを設定します。 サポートは設定しません。

>[!NOTE]
>
>共有ユーザーは、共有アクセスを他のユーザーに付与または転送できません。

詳細な手順については、「[&#x200B; アカウントを共有 [!DNL Commerce] する](/help/getting-started/commerce-account-share.md)」を参照してください。

>[!MORELIKETHIS]
>
>- [Share a [!DNL Commerce] account](commerce-account-share.md) – 信頼できるユーザーに制限されたアクセス権を付与する
>- [Adobe Commerce アカウントを移行](commerce-account-transfer.md) – 新しい連絡先または電子メールアドレスに所有権を移行する
>- [&#x200B; アカウントを保護 [!DNL Commerce] する](commerce-account-secure.md) – 二段階認証を有効にする
>- [Adobe CommerceのExperience League サポートユーザーガイド &#x200B;](https://experienceleague.adobe.com/ja/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide)：サポートケースの提出と管理
