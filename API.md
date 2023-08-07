### ログイン
| 機能 | メソッド | URL | 備考 |
| ---- | ---- | ---- | ---- |
| Google ログイン | GET | /auth/google/login |
| Google ログアウト | GET | /auth/google/logout |

### ユーザ
| 機能 | メソッド | URL | 備考 |
| ---- | ---- | ---- | ---- |
| ユーザ新規登録 | POST | /api/users |
| ユーザプロフィール編集 | PUT | /api/users |
| お気に入りしたシェフ一覧 | GET | /api/users/favorite/chefs |
| シェフお気に入り登録 | POST | /api/users/favorite/chefs/:id |
| シェフお気に入り解除 | POST | /api/users/unfavorite/chefs/:id |
| シェフをお気に入りしているか | GET | /api/users/isfavorite/chefs/:id |
| お気に入りしたレシピ一覧 | GET | /api/users/favorite/recipes |
| レシピお気に入り登録 | POST | /api/users/favorite/recipes/:id |
| レシピお気に入り解除 | POST | /api/users/unfavorite/recipes/:id |
| レシピをお気に入りしているか | GET | /api/users/isfavorite/recipes/:id |

### レシピ
| 機能 | メソッド | URL | 備考 |
| ---- | ---- | ---- | ---- |
| レシピ検索 | GET | /api/recipes/search |
| レシピ投稿 | POST | /api/recipes |
| レシピ編集 | PUT | /api/recipes/:id |
| レシピ削除 | DELETE | /api/recipes/:id |
| 注目のレシピ一覧 | GET | /api/trend-recipes | /api/recipes/trend でもいいかも |
| レシピ詳細 | GET | /api/recipes/:id | 材料と作り方と一緒にしてもいいかも |
| レシピの材料 | GET | /api/recipes/:id/ingredients |
| レシピの作り方 | GET | /api/recipes/:id/making |


### シェフ
| 機能 | メソッド | URL | 備考 |
| ---- | ---- | ---- | ---- |
| シェフ検索 | GET | /api/chefs/search |
| 話題のシェフ一覧 | GET | /api/featured-chefs | /api/chefs/featured でもいいかも |
| シェフ詳細 | GET | /api/chefs/:id | シェフが投稿したレシピ一覧も含める？分ける？ |
| シェフのリンク一覧 | GET | /api/chefs/:id/links |
| シェフのレシピ一覧 | GET | /api/chefs/:id/recipe |

### 買い物リスト
| 機能 | メソッド | URL | 備考 |
| ---- | ---- | ---- | ---- |
| 買い物リスト | GET | /api/lists |
| 買い物リストを追加 | POST | /api/lists |
| 買い物リストを編集 | PUT | /api/lists/:id | リストの入れ替えはどうする？ |
| 買い物リストを削除 | DELETE | /api/lists/:id |

