# CloudQueries Examples

        ## GetCustomerById

        ```json
        {
  "specversion": "0.1",
  "id": "qry-2222",
  "source": "urn:app:customer-portal",
  "type": "com.cloudmessages.query",
  "time": "2026-04-06T11:59:00Z",
  "queryname": "GetCustomerById",
  "target": "urn:service:customer-read-model",
  "responsemode": "sync",
  "correlationid": "corr-789",
  "requestid": "req-123",
  "data": {
    "customerId": "cust-1001"
  }
}
        ```

        ## SearchCustomersByRegion

        ```json
        {
          "specversion": "0.1",
          "id": "qry-region-1",
          "source": "urn:app:sales-console",
          "type": "com.cloudmessages.query",
          "time": "2026-04-06T13:00:00Z",
          "queryname": "SearchCustomersByRegion",
          "target": "urn:service:customer-read-model",
          "responsemode": "sync",
          "data": {
            "region": "EMEA",
            "pageSize": 50
          }
        }
        ```

        ## RunTradeHistoryReport async

        ```json
        {
          "specversion": "0.1",
          "id": "qry-trade-report-1",
          "source": "urn:app:risk-console",
          "type": "com.cloudmessages.query",
          "time": "2026-04-06T13:05:00Z",
          "queryname": "RunTradeHistoryReport",
          "target": "urn:service:reporting",
          "responsemode": "async",
          "responseaddress": "urn:queue:report-results",
          "data": {
            "fromDate": "2026-01-01",
            "toDate": "2026-03-31"
          }
        }
        ```

        ## SubscribeToPriceStream

        ```json
        {
          "specversion": "0.1",
          "id": "qry-stream-1",
          "source": "urn:app:trader-desktop",
          "type": "com.cloudmessages.query",
          "time": "2026-04-06T13:10:00Z",
          "queryname": "SubscribeToPriceStream",
          "target": "urn:service:market-data",
          "responsemode": "stream",
          "data": {
            "symbols": ["AAPL", "MSFT"]
          }
        }
        ```

        ## ExportDailyPositions batch

        ```json
        {
          "specversion": "0.1",
          "id": "qry-batch-1",
          "source": "urn:app:operations",
          "type": "com.cloudmessages.query",
          "time": "2026-04-06T13:20:00Z",
          "queryname": "ExportDailyPositions",
          "target": "urn:service:position-reports",
          "responsemode": "batch",
          "data": {
            "businessDate": "2026-04-05",
            "format": "csv"
          }
        }
        ```
