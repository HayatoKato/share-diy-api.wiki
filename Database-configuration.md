## DB List
<dl>
    <dt>articles</dt>
    <dd>記事情報テーブル</dd>
    <dt>article_steps</dt>
    <dd>記事の手順テーブル</dd>
    <dt>users</dt>
    <dd>ユーザーテーブル</dd>
    <dt>categories</dt>
    <dd>カテゴリーテーブル</dd>
    <dt>likes</dt>
    <dd>お気に入りテーブル</dd>
</dl>

## DB List（Futures）
<dl>
    <dt>tags</dt>
    <dd>タグ情報テーブル</dd>
    <dt>contests</dt>
    <dd>コンテスト情報テーブル</dd>
    <dt>follows</dt>
    <dd>フォロー情報テーブル</dd>
    <dt>comments</dt>
    <dd>コメント情報テーブル</dd>
</dl>

## DB Detail

### articles
| name        | type        | limit   |
|:------------|------------:|:-------:|
| article_id  |     integer |    --   |
| title       |      string |    50   |
| description |      string |  1000   |
| image       |      string |   500   |
| user_id     |     integer |    --   |
| category_id |     integer |    --   |
| user_id     |     integer |    --   |
| status_id   |     integer |    --   |
| created_at　|    datetime |    --   |
| updated_at  |    datetime |    --   |

### steps
| name             | type        | limit   |
|:-----------------|------------:|:-------:|
| article_step_id  |     integer |    --   |
| article_id       |     integer |    --   |
| title            |      string |    50   |
| image            |      string |   500   |
| order            |     integer |    --   |
| created_at     　|    datetime |    --   |
| updated_at       |    datetime |    --   |

### users
| name         | type        | limit   |
|:-------------|------------:|:-------:|
| user_id      |     integer |    --   |
| nickname     |     integer |    --   |
| email        |     integer |    --   |
| title        |      string |    50   |
| image        |      string |   500   |
| introduction |      string |   500   |
| created_at 　|    datetime |    --   |
| updated_at   |    datetime |    --   |


### users
| name         | type        | limit   |
|:-------------|------------:|:-------:|
| user_id      |     integer |    --   |
| nickname     |     integer |    --   |
| email        |     integer |    --   |
| title        |      string |    50   |
| image        |      string |   500   |
| introduction |      string |   500   |
| created_at 　|    datetime |    --   |
| updated_at   |    datetime |    --   |


### categories
| name         | type        | limit   |
|:-------------|------------:|:-------:|
| category_id  |     integer |    --   |
| name         |     integer |    --   |
| created_at 　|    datetime |    --   |
| updated_at   |    datetime |    --   |


### likes
| name         | type        | limit   |
|:-------------|------------:|:-------:|
| like_id      |     integer |    --   |
| article_id   |     integer |    --   |
| user_id      |     integer |    --   |
| created_at 　|    datetime |    --   |
| updated_at   |    datetime |    --   |

