### 構文の書き方 [公式のdoc](https://kysely.dev/docs/intro)を読んでもすぐ見つからなかった点など
#### countの構文
  - https://zenn.dev/coji/articles/df5468758c18ec

#### where句でlike operatorの使い方
  - [API docのwhereの説明の最後の方にかかれています](https://kysely-org.github.io/kysely-apidoc/interfaces/WhereInterface.html#where) 
  - 「like」は小文字で書く必要あり

#### 親子テーブルをネスト形式で取得する書き方
   - [Document](https://kysely.dev/docs/examples/SELECT/nested-array)のExample>Select>NestedArrayにクエリ文が書かれていますが、下記例のように"kyseley/helper/mysql"のimportが必要な点がDocumentに書かれていないのでこの場で共有。
   - import元の「kyseley/helper/mysql」が補完でも出てこなかった。
   - NestedArrayに関するさらなる詳細は、[Kyselyのgithubのrecipe](https://github.com/kysely-org/kysely/blob/master/site/docs/recipes/relations.md)に記載

```
#Recipeテーブル取得時にそれに紐づく、材料（RecipeIngridient）、作り方（RecipeCookingProcedure）、レシピのリンク（RecipeLink）、レシピ作成者（User）をまとめて取得する例

import { jsonArrayFrom } from "kysely/helpers/mysql";←コレ要記載！！補完で出てこないので注意。

import { db } from "@/lib/kysely";

export async function getRecipeById(id: string) {
　　　　// これでレシピデータを1件とったら、それに紐づく、別テーブルの材料、作り方、リンク、シェフが紐づけてとってこれる
  return db
    .selectFrom("Recipe")
    .selectAll("Recipe")
    .select((eb) => [
      //紐づくUser取得
      jsonArrayFrom(
        eb
          .selectFrom("User")
          .select(["User.id", "User.name"])
          .whereRef("User.id", "=", "Recipe.userId")
          .where("User.deletedAt", "is", null),
      ).as("User"),
      //紐づくRecipeImage取得
      jsonArrayFrom(
        eb
          .selectFrom("RecipeImage")
          .select(["RecipeImage.id", "RecipeImage.imgSrc", "RecipeImage.sort"])
          .whereRef("RecipeImage.recipeId", "=", "Recipe.id")
          .where("RecipeImage.deletedAt", "is", null)
          .orderBy("RecipeImage.sort", "asc"),
      ).as("RecipeImage"),
      //紐づくRecipeIngredient取得
      jsonArrayFrom(
        eb
          .selectFrom("RecipeIngredient")
          .select(["RecipeIngredient.id", "RecipeIngredient.name", "RecipeIngredient.sort"])
          .whereRef("RecipeIngredient.recipeId", "=", "Recipe.id")
          .where("RecipeIngredient.deletedAt", "is", null)
          .orderBy("RecipeIngredient.sort", "asc"),
      ).as("RecipeIngredient"),
      //紐づくRecipeCookingProcedure取得
      jsonArrayFrom(
        eb
          .selectFrom("RecipeCookingProcedure")
          .select(["RecipeCookingProcedure.id", "RecipeCookingProcedure.name", "RecipeCookingProcedure.sort"])
          .whereRef("RecipeCookingProcedure.recipeId", "=", "Recipe.id")
          .where("RecipeCookingProcedure.deletedAt", "is", null)
          .orderBy("RecipeCookingProcedure.sort", "asc"),
      ).as("RecipeCookingProcedure"),
      //紐づくRecipeLink取得
      jsonArrayFrom(
        eb
          .selectFrom("RecipeLink")
          .select(["RecipeLink.id", "RecipeLink.url", "RecipeLink.category", "RecipeLink.sort"])
          .whereRef("RecipeLink.recipeId", "=", "Recipe.id")
          .where("RecipeLink.deletedAt", "is", null)
          .orderBy("RecipeLink.sort", "asc"),
      ).as("RecipeLink"),
    ])
    .where("Recipe.isPublic", "=", 1)
    .where("Recipe.deletedAt", "is", null);
}
```

### クエリログのはきだし
-　[#109](https://github.com/qin-team-recipe/08-recipe-app/pull/109)
