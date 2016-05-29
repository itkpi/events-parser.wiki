Для того щоб запустити щось, треба згенерувати Signed URL.

### [Усі категорії](https://secure.meetup.com/meetup_api/console/?path=/2/categories)

`https://api.meetup.com/2/categories?&sign=true&photo-host=public&page=200`

### [Усі мітап-групи по категоріям](https://secure.meetup.com/meetup_api/console/?path=/find/groups)

`https://api.meetup.com/find/groups?&sign=true&photo-host=public&country=UA&location=Kyiv&radius=50&category=4,6,34&page=150&only=next_event,link,group_photo,photos`

Категорії груп, що нас можуть зацікавити:
```
{

    "name": "Community & Environment",
    "sort_name": "Community & Environment",
    "id": 4,
    "shortname": "Community"

},
{

    "name": "Education & Learning",
    "sort_name": "Education & Learning",
    "id": 6,
    "shortname": "Education"

},
{

    "name": "Tech",
    "sort_name": "Tech",
    "id": 34,
    "shortname": "Tech"

},
```

У всіх груп є поле `"next_event": {`


А [тут](http://www.meetup.com/meetup_api/docs/:urlname/#get), крім `next_event` описується `last_event`. Та найкраще підійде поле `event_sample`

### [OpenEvents](https://secure.meetup.com/meetup_api/console/?path=%2F2%2Fopen_events) - івенти по території

`https://api.meetup.com/find/groups?&sign=true&photo-host=public&country=UA&location=Kyiv&radius=50&category=4,6,34&page=150&only=next_event,link,group_photo,photos`

Мабуть, самий адекватний метод.

### [Dashboard](https://secure.meetup.com/meetup_api/console/?path=/dashboard)

З цікавого:

```
stats
  nearby_events - Number of upcoming events in the member's local area, returned when there are no upcoming events
  upcoming_events - Number of upcoming Meetup events in member's groups
```
