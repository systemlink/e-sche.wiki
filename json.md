### /api/events/:id

```
event: {
  id: イベントのID,
  title: イベントのタイトル,
  note: イベントの内容,
  dates: [
    {
      date: イベント開催候補日,
      answers: [
        {
          name: 参加者名
        }
      ]
    }
  ],
  answers: [
    {
      name: 参加者名
    }
  ]
}
```