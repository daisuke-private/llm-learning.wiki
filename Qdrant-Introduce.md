
# Qdrant速習 公式ドキュメント

 - [Qdrant 公式HP](https://qdrant.tech/documentation/overview/)
 - [Qdrant DeepWiki](https://deepwiki.com/qdrant/qdrant-client/4.2-batch-operations)
 - [Qdrant Github](https://www.bing.com/search?pglt=299&q=Qdrant+git&cvid=c093abb998af4da48c06d83eaef2d9c2&gs_lcrp=EgRlZGdlKgYIABBFGDkyBggAEEUYOTIGCAEQABhAMgYIAhAAGEAyBggDEAAYQDIGCAQQABhAMgYIBRAAGEAyBggGEEUYPDIGCAcQRRg8MgYICBBFGDzSAQgxOTY4ajBqMagCALACAA&FORM=ANNTA1&PC=ASTS)
 - [Qdrant Huggingface](https://huggingface.co/learn/cookbook/code_search)

## Qdrantに接続する

```python
from qdrant_client import QdrantClient, models
client = QdrantClient(
    host = "localhost",
    port = 6333,
    grpc_port = 6334,
    prefer_grpc = True,
    timeout = 300
)
```

## クライアント情報を取得する
```python
# 接続情報
client.info()

# コレクションの設定
client.get_collection(collection_name = "latency_bench_1")

# コレクション登録件数
client.count(collection_name = "latency_bench_1")

# コレクション一覧を取得する
collections = client.get_collections()
for collection in collections.collections:
    print(collection.name)

# コレクションを削除する
client.delete_collection(collection_name = "latency_bench_1")
```

## コレクションを作成する

```python
from qdrant_client.models import HnswConfigDiff
from qdrant_client.models import VectorParams, Distance
from qdrant_client.models import OptimizersConfigDiff # コレクションの制御パラメータ
from qdrant_client.models import WalConfigDiff # Walの設定
from qdrant_client.models import PointStruct # point型
from qdrant_client.models import SearchParams
from qdrant_client import models

Qdrant_client = QdrantClient(
        host = "localhost",
        port = 6333,
        grpc_port = 6334,
        prefer_grpc = True,
        timeout = 300
        )

# HNSWの設定
hnsw_config = HnswConfigDiff(
            m = 16, # 各ノードが保持する近傍ノード数（探索の精度・速度に影響）
            ef_construct = 100, # インデックス構築時の探索範囲（大きいほど精度↑・構築時間↑）
            full_scan_threshold = 10000, # ベクトル数がこの値以下なら HNSW を使わず線形探索に切り替えるしきい値
            max_indexing_threads = 0, # インデックス構築に使うスレッド数（並列処理）
            on_disk = False, # True の場合、インデックスをメモリではなくディスクに置く（メモリ節約）
            payload_m = None # ペイロード（属性付き検索）用の HNSW グラフの近傍ノード数
            )


# コレクションの名前付きベクトル設定
vectors_config = {
    "DENSE_ALL" : VectorParams(
        size = 1536,
        distance = Distance.COSINE,
        hnsw_config = hnsw_config,
        quantization_config = None,
        on_disk = "false",
        datatype = "float16", # default : float32(4バイト)
        # メモリやディスクの使用量が変わる / float32 / float16 / uint8
        multivector_config=models.MultiVectorConfig(
            comparator=models.MultiVectorComparator.MAX_SIM
        ),
        ),
    "DENSE_SUMMARY" : VectorParams(
        size = 1536,
        distance = Distance.COSINE,
        hnsw_config = hnsw_config,
        quantization_config = None,
        on_disk = "false",
        datatype = "float16",
        # メモリやディスクの使用量が変わる/default : float32, etc. float16/uint8
        multivector_config=models.MultiVectorConfig(
            comparator=models.MultiVectorComparator.MAX_SIM
        ),
        )
    }

# コレクションの自動制御の最適化
optimizers_config = OptimizersConfigDiff(
        deleted_threshold = 0.2,
        vacuum_min_vector_number = 1000,
        default_segment_number = 0,
        max_segment_size = None,
        memmap_threshold = None, # それ以上の値のデータはディスク配置
        indexing_threshold = 20000, # 20000件以下は総当たりのほうが速い
        flush_interval_sec = 5,
        max_optimization_threads = None
        )

# Write-Ahead Log設定
wal_config = WalConfigDiff(
    wal_capacity_mb = 32,
    wal_segments_ahead = 0
    )

# 最適化した検索パラメータ
search_params = SearchParams(
    hnsw_ef = 128,
    exact = True, # 総当たりで類似度検索をするか(HNSWのオンオフ)
    quantization = None,
    indexed_only = False
)

# コレクションを作成
Qdrant_client.create_collection(
    collection_name = "agentic_testset",
    vectors_config = vectors_config,
    sparse_vectors_config = None,
    shard_number = 1,
    sharding_method = None,
    replication_factor = 1,
    write_consistency_factor = 1,
    on_disk_payload = True,
    hnsw_config = hnsw_config,
    optimizers_config = optimizers_config,
    wal_config = wal_config,
    quantization_config = None,
    timeout = None,
    strict_mode_config = None
)

# コレクション一覧を取得する
collections = Qdrant_client.get_collections()
```

## コレクションにデータを投入する

```python
# データベースのコネクションを作成
print("Qdrantコネクションを作成しています...")
Qdrant_client = QdrantClient(
        host = "localhost",
        port = 6333,
        grpc_port = 6334,
        prefer_grpc = True,
        timeout = 300
        )

# collectionsのスキーマを取得する
Qdrant_client.info()
Qdrant_client.get_collection(collection_name = "law_doc")

# embeddingモデルをロード
embeddings = OpenAIEmbeddings(
    api_key = api_key,
    model="text-embedding-3-small"
)

# CSVをロードする
# カラム構成: 法名 / 条文セクション / 条文番号 / 制定日 / 条文
path = r"C:\Qdrant\飛行法に関する条文データセット.csv"
data = pd.read_csv(path, encoding="cp932")

data_embeddings = embeddings.embed_documents(data["条文"].tolist())
data["embeddings"] = data_embeddings

# PointStructのリストを作成
points = []
for index, row in data.iterrows():
    # メタデータ
    payload = {
        "name": row["法名"],
        "section": row["条文セクション"],
        "number": row["条文番号"],
        "date": row["制定日"],
        "text": row["条文"],
    }
    # PointStructの作成
    point = PointStruct(
        id=str(uuid.uuid4()),  # 一意のIDを生成
        vector={
            "DENSE_ALL": row["embeddings"],
            "DENSE_SUMMARY": row["embeddings"]
        },
        payload=payload
    )
    points.append(point)

# 複数ベクトルを投入
Qdrant_client.upsert(
    collection_name = "agentic_testset",
    points = points,
    wait = True
    )
```
<img width="581" height="239" alt="image" src="https://github.com/user-attachments/assets/d279db2b-3f74-40a1-a622-6dc0ee57c420" />

### 使い分けの指針

 - 特定のポイントが欲しい場合: retrieveを使用
 - 条件に合うポイントを探す場合: scrollを使用
 - 全データを処理したい場合: scrollを使用
 - リアルタイムな個別アクセス: retrieveを使用
 - バッチ処理: scrollを使用
retrieveは「特定のものを取ってくる」、scrollは「条件に合うものを順番に見ていく」というイメージ

| 項目 | retrieve | scroll |
|------|----------|--------|
| **アクセス方法** | ID指定 | 順次走査 |
| **データ量** | 少量・特定 | 大量・一括 |
| **フィルタリング** | 不可 | 可能 |
| **ページネーション** | 不要 | サポート |
| **パフォーマンス** | 高速 | 中程度 |


## データ取得を実行
```python
# uuidで指定する
res = Qdrant_client.retrieve(
    collection_name = "agentic_testset",
    ids = [points[0].id],
    with_payload = True,
    with_vectors = True
)

res[0].payload


# 特定のメタデータのデータを取得する
res = Qdrant_client.scroll(
    collection_name = "agentic_testset",
    scroll_filter = models.Filter(
        must = [
            models.FieldCondition(
                key = "name",
                match = models.MatchValue(value = "飛行ルート法")
                ),
        ]
    ),
    limit = 100,
    with_payload = True,
    with_vectors = False,
)

len(res[0])
```










