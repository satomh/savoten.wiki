## 定義

- EventItems

|    Name     |  Type  |        Description         |
| ----------- | ------ | -------------------------- |
| id          | int    | primarykey(auto increment) |
| name        | string |                            |
| description | string |                            |
| seats       | int    | numnber of winning people  |
| max_choice  | int    |                            |
| min_choice  | int    |                            |
| event_id    | int    | foreign key restriction    |

```
## 補足
id: 1,2,3...のユニークID
name: 委員長, 副委員長, 書記...
desc: 自由記入欄
seats: 1,2,3... 例：書記に何人なれるかの値
max_choice: 1ユーザーが投票できる最大数(例：書記選には3回投票できる)
min_choice: 1ユーザーが投票する必要のある最低数(例：委員長選には必ず誰かに1票入れる必要がある)
event_id: このevent_itemを所有するeventのid
```

## 構成例
- event(労組選挙)
  - event_items1(委員長1人)
  - event_items2(副委員長1人)
  - event_items3(書記3人)