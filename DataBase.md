**Table 1: shopping-list**
* list-id (PK)
* date
* supermarket
* total-price

**Table 2: items**
* item-id (PK)
* name
* tranlation

**Table 3: list-itiem**
* list-item-id (PK)
* list-id (FK)
* item-id (FK)
* price
* price-type
