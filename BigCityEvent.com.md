1. __/api/v1/event/:id__
<br><br>Example: `http://bigcityevent.com/api/v1/event/NpDNqmfB2y9c2iLbn`

2. __/api/v1/events/__
<br><br>Example: `http://bigcityevent.com/api/v1/events/?limit=5&dateFrom=2016-08-17&dateTo=2016-08-17&timeFrom=12&timeTo=20&priceTo=200&tag=ART_EVENT`

| Query params (optional):| Type                                          |
|:------------------------|:----------------------------------------------|
| skip                    | int (сколько событий пропустить)              |
| limit                   | int (сколько событий загрузить)               |
| timeFrom, timeTo        | int (час)                                     |
| dateFrom, dateTo        | string (ISO 8601 YYYY-MM-DD)                  |
| priceFrom               | float                                         |
| priceTo                 | float (до 1000, после 1020 - не используется) |
| tag                     | string                                        |

__Tags:__  
* ART_EVENT
* BOOK_EVENT
* MOVIE_EVENT
* __VOLUNTEERING__
* FAMILY_EVENT
* FESTIVAL_EVENT
* RELIGIOUS_EVENT
* SHOPPING
* COMEDY_EVENT
* MUSIC_EVENT
* DANCE_EVENT
* NIGHTLIFE
* THEATER_EVENT
* DINING_EVENT
* FOOD_TASTING
* __CONFERENCE_EVENT__
* __MEETUP__
* LECTURE
* __WORKSHOP__
* FITNESS
* SPORTS_EVENT
* OTHER