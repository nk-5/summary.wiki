# DB Structure

summary use Firebase [Cloud Firestore](https://firebase.google.com/docs/firestore/?authuser=1) <br>
so, rule base Firestore architecure <br>
[Firestore more details](https://firebase.google.com/docs/firestore/data-model?authuser=1)

## rooms

```
{
  rooms: {
    0: {
      ranks: {
        bike maker rank {
          state: 0,
          items: {
            0: {
              name: honda,
              icon: image path (storage reference)
            },
            1: {
              name: kawasaki,
              icon: image path (storage reference)
            },
            2: {
              name: suzuki
              icon: image path (storage reference)
            }
          },
        car maker rank {
          state: 1,
          items: {
            ...
          },
      },
      users: {
        nk5: {
          state: 0
        },
        hkrtkd: {
          state: 1
        }
      },
    }
  }
}
```

| column | type | detail |
|:----:|:--------------------------:|:---------:|
| rooms           | collection  | ルームの情報を保持 |
| 0               | document id | ルーム名はランダムな文字列か追加時にインクリメントさせる |
| ranks       | collection  | ルームに紐づくランキング一覧 |
| bike maker rank | document id | ルームに紐づくランキング名 (/ranks/rank) |
| state               | number      | ランキングの状態値 |
|                     | 0           | 準備中 |
|                     | 1           | 開催中 |
|                     | 2           | 終了 |
| items               | collection    | ランキングの対象項目 |
| name　　　　　　　　　　　　　　　　　　　　　　　　　　　　　  | string        | ランキングの項目名
| icon                | string      | ランキングのアイコン　（Cloud Storage reference path） |
| users       | collection  | ルームに紐づくユーザ一覧 |
| nk5 | document id | ルームに紐づくユーザ名 (/users/user) |
| state               | number      | ルームに対するユーザの状態値 |
|                     | 0           | ルーム招待中 |
|                     | 1           | 参加済み |
|                     | 2           | 招待を破棄 |
## users

```
{
  users: {
    nk5: {
      rooms: {
        room1: {}
      },
      organizations: {
        ArgentVGL: {
          groups: {
            engineers
          }
        }
      },
      ranks: {
        bike maker rank: {}
      },
      age: 23,
      email: "test@gmail.com",
      icon: binary,
      password: "xxxxxxxx",
      gender: 0,
    }
  }
}
```

| column | type | detail |
|:----:|:--------------------------:|:---------:|
| users           | collection  | ユーザの情報を保持 |
| nk5             | document id | ユーザ名（user_name） |
| rooms           | collection  | 一時的なユーザに紐づくルームを保持 |
| room1           | document id | 一時的なユーザに紐づくルームid |
| organizations   | collection  | ユーザに紐づく組織を保持 |
| ArgentVGL       | document id | ユーザに紐づく組織名 (organization_name) |
| groups          | collection  | ユーザが所属する組織に紐づくグループを保持 |
| engineers       | document id | ユーザが所属する組織に紐づくグループ名 (group_name) |
| ranks           | collection  | ユーザに紐づくランキングを保持 |
| bike maker rank | document id | ユーザに紐づくランキング名 (rank_name) |
| age             | number      | ユーザの年齢 |
| email           | string      | ユーザのメールアドレス |
| icon            | binary      | ユーザのアイコン（Cloud Storageのreference） |
| password        | string      | ユーザのパスワード |
| gender             | number      | ユーザの性別（ 0: 男性, 1: 女性 |


## organizations

```
{
  organizations: {
   ArgentVGL : {
      groups: {
        engineers: {
          users: {
            nk5,
            hkrtkd
          },
        },
        consultants : {
        ...
      }
      users: {
        nk5,
        hkrtkd
      },
      icon: binary,
    }
  }
}
```

| column | type | detail |
|:----:|:--------------------------:|:---------:|
| organizations   | collection  | 組織の情報を保持 |
| ArgentVGL       | document id | 組織名 (organization_name) |
| groups          | collection  | 組織に紐づくグループの情報を保持 |
| engineers       | document id | グループ名 (group_name) |
| users           | collection  | 組織/グループに紐づくユーザを保持 |
| nk5             | document id | グループに紐づくユーザ名（user_name） |
| icon            | binary      | グループのアイコン |

## ranks

```
{
  ranks: {
   bike maker rank: {
      users: {
        nk5: {
          state: 1,
          result: {
            honda: 2,
            kawasaki: 1,
            suzuki: 3,
          }
        }
        hkrtkd: {
          state: 0,
          result: {
            honda: 1,
            kawasaki: 2,
            suzuki: 3,
          }
        }
      },
      admin: "nk5",
      category: 0,
      items: {
        0: {
          name: honda,
          counts: 12,
          icon: image/path (storage path)
        }
        1: {
          name: suzuki,
          counts: 7,
          icon: image/path (storage path)
        },
        2: {
          name: kawasaki,
          counts: 20,
          icon: image/path (storage path)
        },
      }
      deadline: "2017-10-01 12:00:00",
      icon: binary,
      permission: 0,
      minimum_requirement: 5,
      result_scope: true,
      scope: false,
      state: 0,
      type: 0,
      comments: {
        nk5: "hoge hoge",
        hkrtkd: "fuga fufa"
      }
    }
  }
}
```

| column | type | detail |
|:----:|:--------------------------:|:---------:|
| ranks               | collection  | ランキングの情報を保持 |
| bike maker rank     | document id | ランキング名 (rank_name) |
| users               | collection  | ランキングに紐づくユーザを保持 |
| nk5                 | document id | ランキングに紐づくユーザ名（user_name） |
| state               | number      | ランキングに対するユーザの状態値 |
|                     | 0           | ランキング招待中 |
|                     | 1           | 参加済み |
|                     | 2           | 招待を破棄 |
| result         | object      | ランキングの投票結果 |
|                 | honda       | ユーザが投票した時の情報を保持 |
| admin               | string      | ランキングを作成したユーザ名 |
| category            | number      | ランキングのカテゴリ |
| items             | collection      | ランキングの対象 |
| item0             | document id      | ランキングの項目 |
|                     | name   | ランキングの項目名 |
|                     | count   | ランキングの投票数 |
|                     | icon   | ランキングのイメージ |
| deadline            | date        | ランキングの締め切り日 |
| icon                | binary      | ランキングのアイコン　（Cloud Storage reference path） |
| permission          | number      | ランキングの権限 |
|                     | 0           | 全て可能 |
|                     | 1           | 閲覧のみ |
|                     | 2           | 編集可 |
|                     | 3           | 削除可 |
| minimum_requirement | number      | publicのランキングにおいて必要人数|
| result_scope        | bool        | ランキング結果の公開範囲（true: 公開, false: 非公開 |
| scope               | bool        | ランキングの公開範囲（true: 公開, false: 非公開 |
| state               | number      | ランキングの状態値 |
|                     | 0           | 準備中 |
|                     | 1           | 開催中 |
|                     | 2           | 終了 |
|                     | 3           | なんかもう一ついる気がするけど忘れた |
| type                | number      | ランキングの種類（0: 投票形式, 1: ランキング形式 |
| comments            | object      | ランキングに対するコメント |
|                     | nk5: string | コメントしたユーザ名（usersのdocument id）: コメント |


## tags

※ 不必要かもなので、一旦スルー。

```
{
  tags: {
    bike : {
      bike maker rank: {}
    },
    honda : {
      bike maker rank: {}
      car maker rank: {}
    },
  }
}
```

| column | type | detail |
|:----:|:--------------------------:|:---------:|
| tags            | collection  | タグの情報を保持 |
| bike            | document id | タグ名 (tag_name) |
| bike maker rank | string      | ランキング名 (rank_name) |
