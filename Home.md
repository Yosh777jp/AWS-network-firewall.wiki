Welcome to the AWS-network-firewall wiki!

<html>
<body>
<!--StartFragment-->
サービス | 適用対象（OSI レイヤー） | 適用対象（AWS サービス） | 主な機能 | 課金方法
-- | -- | -- | -- | --
AWS WAF | レイヤー7（アプリケーション層） | CloudFront, Application Load Balancer (ALB), API Gateway | ウェブリクエストのフィルタリング、SQLインジェクションやXSSなどの防止、自分で定義したルールに基づくリクエストの制御 | リクエスト数と作成したWebACL（Access Control List）およびルールの数に基づいて課金されます。また、リージョンによって費用は変動します。
AWS Shield | レイヤー3/4（ネットワーク層/トランスポート層） | エッジロケーションのレベル（Shield Standard） / CloudFront, Route53, Elastic Load BalancingなどのAWSサービス（Shield Advanced） | DDoS攻撃からの保護。Shield Standardは無料で全てのAWS顧客に自動的に提供され、Shield Advancedは有料でより高度な保護とサポートを提供します。 | Shield Standardは無料、Shield Advancedは月額固定料金と利用したAWSリソースのコストの一部に基づいて課金されます。
AWS Network Firewall | レイヤー3/4（ネットワーク層/トランスポート層） | Amazon VPC | VPC内のネットワークトラフィックを管理し、不正なネットワークアクティビティを防ぐ。プロトコルやポートに対する許可・拒否ルールを作成できます。 | ファイアウォールエンドポイントの時間単位利用料金、プロセスしたデータ量による課金、およびステートフルルールの数による課金に基づきます。

<!--EndFragment-->
</body>
</html>