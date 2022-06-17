# Type
Elke message heeft een type, op die manier kan je checken wat je ermee moet doen en welke datafields het heeft.

### Type list
| Type | Summary |
| --- | --- |
| [Error](#error) | Als er iets fout gaat? |
| Message | Data die naar een specifieke client wordt gestuurd |
| Identify | De client identificeren |

## Error
Hieronder zie je alle errors die zich kunnen voordoen.
Elke error heeft een unieke code om het sneller te kunnen zien wat er fout gaat.

### Voorbeeld
```json
{
    "type": "error",
    "reason": "Error message",
    "code": xxx
}
```

### Code list
| Code | Reason |
| --- | --- |
| 101 | Unparsable data |
| 102 | Type not found |
| 103 | Missing property |
| 104 | Not identified |
| 105 | Already identified |
| 106 | Recipient not found |

## Message
INFORMATIE OVER MESSAGE

### Voorbeeld
**Versturende client → server**
```json
{
    "type": "message",
    "data": "tekst om te versturen",
    "recipient": "client id om het naar te versturen",
}
```

**Server → ontvangende client**
```json
{
    "type": "message",
    "data": "ontvangen data",
    "sender": "client id die het heeft verstuurd"
}
```

## Identify
Om messages naar elkaar te sturen heb je een ID nodig, daarvoor moet de client zichtzelf eerst identificeren.

### Voorbeeld
**Identificerende client → server**
```json
{
    "type": "identify",
    "id": "client id",
}
```

**Server → identificerende client**
```json
{
    "type": "identify",
    "id": "client id",
}
```