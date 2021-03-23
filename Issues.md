# Issues

| Attribute  | Comment                      |
|------------|------------------------------|
| id         | Issue Id                     |
| author     | unique user uuid             |
| closed_by  | unique user uuid             |
| assignees  | user uuid's connected with & |
| body       | Description of Issue         |
| closed_at  | closed DateTime              |
| created_at | created DateTime             |
| labels     | labels connected with &      |
| state      | current issue state          |
| title      | title of issue               |
| updated_at | last update DateTime         |

# Issues Comments
 
| Attribute  | Comment          |
|------------|------------------|
| id         | Issue Comment Id |
| issue_id   | Issue Id         |
| author     | unique user uuid |
| body       | comment text     |
| created_at | created DateTime |

# Issues Reactions

| Attribute  | Comment                     |
|------------|-----------------------------|
| id         | Issue Reaction Id           |
| issue_id   | Issue Id (optional)         |
| comment_id | Issue Comment Id (optional) |
| author     | unique user uuid            |
| content    | Determines the reaction     |
| created_at | created DateTime            |

# Issues Events

| Attribute  | Comment              |
|------------|----------------------|
| id         | Issue Event Id       |
| issue_id   | Issue Id             |
| author     | unique user uuid     |
| assignee   | unique user uuid     |
| assigner   | unique user uuid     |
| commit_sha | unique sha of commit |
| created_at | created DateTime     |
| event      | determines the event |
| label      | label of the event   |