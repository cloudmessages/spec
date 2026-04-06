# CloudQueryResults Examples

        ## Simple synchronous customer lookup

        ```json
        {
  "specversion": "0.1",
  "id": "qres-2222",
  "source": "urn:service:customer-read-model",
  "type": "com.cloudmessages.queryresult",
  "time": "2026-04-06T11:59:01Z",
  "queryid": "qry-2222",
  "requestid": "req-123",
  "correlationid": "corr-789",
  "status": "completed",
  "complete": true,
  "data": {
    "customerId": "cust-1001",
    "name": "Jane Doe",
    "address": {
      "line1": "8 Queen Street",
      "city": "London",
      "postalCode": "SW1A 1AA",
      "country": "GB"
    }
  }
}
        ```

        ## Paginated search results

        ```json
        {
          "specversion": "0.1",
          "id": "qres-page-1",
          "source": "urn:service:customer-read-model",
          "type": "com.cloudmessages.queryresult",
          "time": "2026-04-06T13:00:01Z",
          "queryid": "qry-region-1",
          "status": "partial",
          "page": 1,
          "nextcursor": "cursor-002",
          "partial": true,
          "data": {
            "customers": [
              {"customerId": "cust-1001", "name": "Jane Doe"}
            ]
          }
        }
        ```

        ## Async accepted report generation

        ```json
        {
          "specversion": "0.1",
          "id": "qres-async-1",
          "source": "urn:service:reporting",
          "type": "com.cloudmessages.queryresult",
          "time": "2026-04-06T13:05:02Z",
          "queryid": "qry-trade-report-1",
          "status": "accepted",
          "requestid": "req-report-1",
          "complete": false
        }
        ```

        ## Streaming chunk

        ```json
        {
          "specversion": "0.1",
          "id": "qres-stream-1",
          "source": "urn:service:market-data",
          "type": "com.cloudmessages.queryresult",
          "time": "2026-04-06T13:10:01Z",
          "queryid": "qry-stream-1",
          "status": "partial",
          "partial": true,
          "data": {
            "symbol": "AAPL",
            "price": 211.42
          }
        }
        ```

        ## File export result

        ```json
        {
          "specversion": "0.1",
          "id": "qres-file-1",
          "source": "urn:service:position-reports",
          "type": "com.cloudmessages.queryresult",
          "time": "2026-04-06T13:20:05Z",
          "queryid": "qry-batch-1",
          "status": "completed",
          "complete": true,
          "links": {
            "download": "https://example.invalid/reports/daily-positions-2026-04-05.csv"
          }
        }
        ```
