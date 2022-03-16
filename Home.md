## **Disgovery API Documentation**

### Disgovery APIs are separated into 4 main categories:

1. Stations APIs
2. Autocomplete APIs
3. Routes APIs
4. Internal APIs

Every API yields data in JSON format which includes 2 objects: `status` and `data`. For each category, navigate to the documentation using the side menu.

### **Status**

Defaults status codes are as follows.

| Status code | Default message         | Description                                                          |
| ----------- | ----------------------- | -------------------------------------------------------------------- |
| `200`       | `OK`                    | The API successfully returned queried values.                        |
| `400`       | `Bad request`           | The API hasn't been supplied with sufficient and correct parameters. |
| `500`       | `Internal server error` | Something went wrong when trying to return queried values.           |

`status` object is always returned when the API is called. Below is the example of the `status` object returned when the API is successfully called.

```json
{
  "status": {
    "status": 200,
    "message": "OK"
  },
  "data": {
    // truncated
  }
}
```

### **Data**

The `data` object returns the data required by the user after calling the API successfully. `data` object can be `undefined` if the status code is either `400` or `500`.
