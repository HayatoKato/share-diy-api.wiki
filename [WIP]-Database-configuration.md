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

## DB Detail

### articles
| name        | type        | limit   |
|:------------|------------:|:-------:|
| article_id  |     integer |    --   |
| title       |      string |    50   |
| description |      string |   500   |
| category_id |     integer |    --   |
| user_id     |     integer |    --   |
| created_at　|    datetime |    --   |
| updated_at  |    datetime |    --   |

