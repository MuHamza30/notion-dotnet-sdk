# Users

All actions in a Notion workspace are associated to a [user](https://developers.notion.com/reference/user), whether it be a bot via a [Notion integration](https://developers.notion.com/docs/getting-started) or a person interacting with Notion’s UI.

These endpoints allow developers to interact with users programmatically by [listing all users](https://developers.notion.com/reference/get-user), [retrieving information about your integration’s bot](https://developers.notion.com/reference/get-self), or [retrieving a specific user](https://developers.notion.com/reference/get-user) in your Notion workspace.

To learn more, read [Notion’s official documentation](https://developers.notion.com/reference/user) for endpoints related to users.

```csharp
UsersController usersController = client.UsersController;
```

## Class Name

`UsersController`

## Methods

* [Retrieve a User](../../doc/controllers/users.md#retrieve-a-user)
* [List All Users](../../doc/controllers/users.md#list-all-users)
* [Retrieve Your Token S Bot User](../../doc/controllers/users.md#retrieve-your-token-s-bot-user)


# Retrieve a User

Retrieve a user object using the ID specified in the request path.

```csharp
RetrieveAUserAsync(
    string id,
    string notionVersion = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |
| `notionVersion` | `string` | Header, Optional | - |

## Response Type

`Task<object>`

## Example Usage

```csharp
string id = "{{USER_ID}}";
string notionVersion = "{{NOTION_VERSION}}";
try
{
    object result = await usersController.RetrieveAUserAsync(
        id,
        notionVersion
    );
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

## Example Response

```
{
  "object": "user",
  "id": "6794760a-1f15-45cd-9c65-0dfe42f5135a",
  "name": "Aman Gupta",
  "avatar_url": null,
  "type": "person",
  "person": {
    "email": "XXXXXXXXXXX"
  }
}
```


# List All Users

Returns a paginated list of user objects for a workspace

```csharp
ListAllUsersAsync(
    string notionVersion = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `notionVersion` | `string` | Header, Optional | - |

## Response Type

`Task<object>`

## Example Usage

```csharp
string notionVersion = "{{NOTION_VERSION}}";
try
{
    object result = await usersController.ListAllUsersAsync(notionVersion);
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

## Example Response

```
{
  "object": "list",
  "results": [
    {
      "object": "user",
      "id": "6794760a-1f15-45cd-9c65-0dfe42f5135a",
      "name": "Aman Gupta",
      "avatar_url": null,
      "type": "person",
      "person": {
        "email": "XXXXXXXXXX"
      }
    },
    {
      "object": "user",
      "id": "92a680bb-6970-4726-952b-4f4c03bff617",
      "name": "Leotastic",
      "avatar_url": null,
      "type": "bot",
      "bot": {
        "owner": {
          "type": "workspace",
          "workspace": true
        }
      }
    }
  ],
  "next_cursor": null,
  "has_more": false
}
```


# Retrieve Your Token S Bot User

```csharp
RetrieveYourTokenSBotUserAsync(
    string notionVersion = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `notionVersion` | `string` | Header, Optional | - |

## Response Type

`Task<object>`

## Example Usage

```csharp
string notionVersion = "{{NOTION_VERSION}}";
try
{
    object result = await usersController.RetrieveYourTokenSBotUserAsync(notionVersion);
}
catch (ApiException e)
{
    // TODO: Handle exception here
    Console.WriteLine(e.Message);
}
```

## Example Response

```
{
  "object": "user",
  "id": "92a680bb-6970-4726-952b-4f4c03bff617",
  "name": "Leotastic",
  "avatar_url": null,
  "type": "bot",
  "bot": {
    "owner": {
      "type": "workspace",
      "workspace": true
    }
  }
}
```

