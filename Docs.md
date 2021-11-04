# Endpoint

The api endpoint is described here.

## ``/ping``

This endpoint is used to check if the server is running.

### Method

``GET``

### Response

#### 200

```json
{"status": "ok"}
```

---

## ``/valid_url``

This endpoint checks if the url is valid for Hitomi Downloader and returns the type if it is valid.

### Method

``POST``

### Body

```json
{"gal_num": "1"}
```

### Response

#### 200

```json
{"type": ["hitomi"]}
```

#### 400

Returned when invalid.

```json
{"error": "not_valied"}
```

Request is wrong

```json
{"error": "bad_request"}
```

---

## ``/download``

This endpoint requests a download into Hitomi Downloader.

### Method

``POST``

### Body

```json
{"gal_num": "1"}
```

### Response

#### 200

```json
{"status": "ok"}
```

---

## ``/cookie``

This endpoint loads the received cookie value into Hitomi Downloader.

### Method

``POST``

### Body

Other arguments may be entered.

reference: https://2.python-requests.org/en/master/api/#requests.cookies.RequestsCookieJar

```json
    {
        "cookies": [
            {
                "name": "value",
                "value": "value",
                "domain": "value",
                "expires": 0
            }
        ]
    }
```

### Response

#### 200

```json
{"status": "ok"}
```

#### 400

If there is no one of 'domain', 'name', or 'value'

```json
{"error": "['domain', 'name', 'value'] is required arguments"}
```

Request is wrong

```json
{"error": "bad_request"}
```
