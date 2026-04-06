# CloudCommandResponses Examples

        ## Completed update

        ```json
        {
  "specversion": "0.1",
  "id": "cmdr-12345",
  "source": "urn:service:customer-profile",
  "type": "com.cloudmessages.commandresponse",
  "time": "2026-04-06T12:00:01Z",
  "commandid": "cmd-12345",
  "requestid": "req-456",
  "correlationid": "corr-789",
  "status": "completed",
  "resourceid": "cust-1001",
  "message": "Customer address updated successfully"
}
        ```

        ## Accepted async create

        ```json
        {
          "specversion": "0.1",
          "id": "cmdr-accepted-1",
          "source": "urn:service:customer-profile",
          "type": "com.cloudmessages.commandresponse",
          "time": "2026-04-06T12:10:01Z",
          "commandid": "cmd-create-customer-1",
          "requestid": "req-create-1",
          "status": "accepted",
          "resourceid": "cust-2002",
          "expectedcompletiontime": "2026-04-06T12:10:10Z"
        }
        ```

        ## Rejected invalid update

        ```json
        {
          "specversion": "0.1",
          "id": "cmdr-rejected-1",
          "source": "urn:service:customer-profile",
          "type": "com.cloudmessages.commandresponse",
          "time": "2026-04-06T12:11:00Z",
          "commandid": "cmd-12345",
          "status": "rejected",
          "reasoncode": "validation_error",
          "message": "Postal code is invalid for the supplied country"
        }
        ```

        ## Deferred long-running workflow

        ```json
        {
          "specversion": "0.1",
          "id": "cmdr-deferred-1",
          "source": "urn:service:trade-workflows",
          "type": "com.cloudmessages.commandresponse",
          "time": "2026-04-06T12:15:00Z",
          "commandid": "cmd-start-trade-recalc-1",
          "status": "deferred",
          "requestid": "req-trade-44",
          "message": "Recalculation has been scheduled"
        }
        ```
