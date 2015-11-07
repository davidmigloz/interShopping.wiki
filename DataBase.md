**Table 1: shopping-list**
* list_id (PK)
* date
* supermarket
* total_price

**Table 2: items**
* item_id (PK)
* name
* translation

**Table 3: list-itiem**
* listItem_id (PK)
* list_id (FK)
* item_id (FK)
* price
* priceType
