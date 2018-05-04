# DB Structure

summary use Firebase [Cloud Firestore](https://firebase.google.com/docs/firestore/?authuser=1) <br>
so, rule base Firestore architecure <br>
[Firestore more details](https://firebase.google.com/docs/firestore/data-model?authuser=1)

## rooms

```
{
  rooms: {
    0: {
      tmp_ranks: {
        bike maker rank,
        car maker rank,
      },
    }
  }
}
```

| column | type | detail |
|:----:|:--------------------------:|:---------:|
| rooms           | collection  | ルームの情報を保持 |
| 0               | document id | ルーム名はランダムな文字列か追加時にインクリメントさせる |
| tmp_ranks       | collection  | ルームに紐づく一時的なランキングを保持 |
| bike maker rank | document id | ルームに紐づくランキング名 (rank_name) |

## users

```
{
  users: {
    nk5: {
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
| organizations   | collection  | ユーザに紐づく組織を保持 |
| ArgentVGL       | document id | ユーザに紐づく組織名 (organization_name) |
| groups          | collection  | ユーザが所属する組織に紐づくグループを保持 |
| engineers       | document id | ユーザが所属する組織に紐づくグループ名 (group_name) |
| ranks           | collection  | ユーザに紐づくランキングを保持 |
| bike maker rank | document id | ユーザに紐づくランキング名 (rank_name) |
| age             | number      | ユーザの年齢 |
| email           | string      | ユーザのメールアドレス |
| icon            | binary      | ユーザのアイコン |
| password        | string      | ユーザのパスワード |
| gender             | number      | ユーザの性別（ 0: 男性, 1: 女性 |


## tmp_users

```
{
  tmp_users: {
    nk5: {
      rooms: {
        room1: {}
      },
    }
  }
}
```

| column | type | detail |
|:----:|:--------------------------:|:---------:|
| tmp_users       | collection  | 一時的なユーザの情報を保持 |
| nk5             | document id | 一時的なユーザ名（user_name） |
| rooms           | collection  | 一時的なユーザに紐づくルームを保持 |
| room1           | document id | 一時的なユーザに紐づくルームid |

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
          state: 1
        }
        hkrtkd: {
          state: 0
        }
      },
      admin: "nk5",
      category: 0,
      choices: {
        honda: 12,
        kawasaki: 20,
        suzuki: 7,
      }
      deadline: "2017-10-01 12:00:00",
      icon: binary,
      permission: 0,
      require_users_count: 5,
      result_scope: true,
      scope: false,
      state: 0,
      type: 0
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
| admin               | string      | ランキングを作成したユーザ名 |
| category            | number      | ランキングのカテゴリ |
| choices             | object      | ランキングの対象 |
|                     | honda: 12   | ランキングの対象名：投票数 |
| deadline            | date        | ランキングの締め切り日 |
| icon                | binary      | ランキングのアイコン |
| permission          | number      | ランキングの権限 |
|                     | 0           | 全て可能 |
|                     | 1           | 閲覧のみ |
|                     | 2           | 編集可 |
|                     | 3           | 削除可 |
| require_users_count | number      | publicのランキングにおいて必要人数|
| result_scope        | bool        | ランキング結果の公開範囲（true: 公開, false: 非公開 |
| scope               | bool        | ランキングの公開範囲（true: 公開, false: 非公開 |
| state               | number      | ランキングの状態値 |
|                     | 0           | 準備中 |
|                     | 1           | 開催中 |
|                     | 2           | 終了 |
|                     | 3           | なんかもう一ついる気がするけど忘れた |
| type                | number      | ランキングの種類（0: 投票形式, 1: ランキング形式 |


## tmp_ranks

```
{
  tmp_ranks: {
   bike maker rank: {
      users: {
        nk5: {
          voted: true
        }
        hkrtkd: {
          voted: true
        }
      },
      tmp_users: {
        hoge: {
          voted: true
        }
      },
      organizations: {
      },
      admin: "nk5",
      choices: {
        honda: 12,
        kawasaki: 20,
        suzuki: 7,
      }
      deadline: "2017-10-01 12:00:00",
      icon: binary,
      result_scope: true,
      state: 0,
      type: 0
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
| voted               | bool        | ランキングに紐づくユーザが投票したかどうか |
| tmp_users           | collection  | ランキングに紐づく一時的なユーザを保持 |
| hoge                | document id | ランキングに紐づく一時的なユーザ名（user_name） |
| organizations       | collection  | 組織に紐づくユーザを保持 |
| admin               | string      | ランキングを作成したユーザ名 |
| category            | number      | ランキングのカテゴリ |
| choices             | object      | ランキングの対象 |
|                     | honda: 12   | ランキングの対象名：投票数 |
| deadline            | date        | ランキングの締め切り日 |
| icon                | binary      | ランキングのアイコン |
| result_scope        | bool        | ランキング結果の公開範囲（true: 公開, false: 非公開 |
| state               | number      | ランキングの状態値 |
|                     | 0           | 準備中 |
|                     | 1           | 開催中 |
|                     | 2           | 終了 |
|                     | 3           | なんかもう一ついる気がするけど忘れた |
| type                | number      | ランキングの種類（0: 投票形式, 1: ランキング形式 |


## tags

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

## comments

```
{
  comments: {
    bike maker rank: {
      users: {
        nk5: {
          comment: "hoge hoge"
        }
      }
    },
  }
}
```

| column | type | detail |
|:----:|:--------------------------:|:---------:|
| comments        | collection  | タグの情報を保持 |
| bike maker rank | document id | コメントがあるランキング名 |
| users           | collection  | コメントしたユーザ |
| nk5             | document id | コメントしたユーザ名 (user_name) |
| comment         | string      | ランキングに対するコメント |

## counts

```
{
  counts: {
    ranks: {
      bike maker rank: {
        users: {
          nk5: {
            answer: {
              honda: 2,
              kawasaki: 1,
              suzuki: 3,
            }
          }
        }
      },
      car maker rank: { ...
    },
    tmp_ranks: {
      music rank: {
        users: {
          nk5: {
            answer: {
              honda: 2,
              kawasaki: 1,
              suzuki: 3,
            }
          }
        }
      },
  }
}
```

| column | type | detail |
|:----:|:--------------------------:|:---------:|
| counts          | collection  | ランキングのユーザ別投票結果情報を保持 |
| ranks           | collection  | ランキングを保持 |
| bike maker rank | document id | 対象のランキング名 |
| tmp_ranks       | collection  | 一時的なランキングを保持 |
| users           | collection  | 投票したユーザ |
| nk5             | document id | 投票したユーザ名 (user_name) |
| answer          | object      | ランキングの投票結果 |
|                 | honda       | ユーザが投票した時の情報を保持 |

