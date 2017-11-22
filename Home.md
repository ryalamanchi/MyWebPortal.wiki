{
  "line": 1,
  "elements": [
    {
      "before": [
      ],
      "line": 4,
      "name": "Delete the test data for pending requests",
      "description": "",
      "id": "delete-the-automation-data-for-the-connect-site;delete-the-test-data-for-pending-requests",
      "after": [
      ],
      "type": "scenario",
      "keyword": "Scenario",
      "steps": [
        {
          "result": {
          },
          "line": 5,
          "name": "user logged into connect application as approver",
          "match": {
            "location": "CreateRoleStepDef.i_login_into_application_asApprover()"
          },
          "keyword": "Given "
        },
        {
          "result": {
            "status": "skipped"
          },
          "embeddings": [
            {
            }
          ],
          "line": 6,
          "name": "I navigated to pending requests tab",
          "match": {
            "location": "CreateRoleStepDef.navigated_to_PendingReqs_from_maintab()"
          },
          "keyword": "When "
        }
      ],
      "tags": [
        {
          "line": 3,
          "name": "@DeletePendingReqs"
        }
      ]
    },