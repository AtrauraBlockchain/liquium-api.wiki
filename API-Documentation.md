This is the Liquium API documentation:

## Organization - *Organization data*

The Organization Data is a JSON Object with all the `categories`, `polls`, and `delegates` of an organization.

### Get

```
/api/organization/:idOrganization
```

`:idOrganization` - address of the Organization contract in the Ethereum Blockchain.

### Parameters

`voter` - address of the voter in the Ethereum Blockchain.

### Example usages

Generic call:

```
curl -i http://localhost:8080/api/organization/0x5b1869d9a4c187f2eaa108f3062412ecf0526b24
```

Indicating voter:

```
curl -i http://localhost:8080/api/organization/0x5b1869d9a4c187f2eaa108f3062412ecf0526b24?voter=0xffcf8fdee72ac11b5c542428b35eef5769c409f0
```

### Success 200

`categories` - JSON Object with `idCategory` as key and a JSON object with the category data as value.

`polls` - JSON Object with `idPoll` as key and a JSON object with the poll data as value.

`delegates` - JSON Object with `idDelegate` as key and a JSON object with the delegate data as value.

If the `voter` address is provided the data returned will include the voter's related information with every category, poll and delegate.

### Example responses

Generic call:

```
{
  "categories": {
    "1": {
      "idCategory": 1,
      "name": "Category1",
      "deleted": false,
      "delegateStatusAddr": "0x0aa93c07f8b74d9ae2f1498ed31df0e12ba78078"
    }
  },
  "polls": {
    "1": {
      "idPoll": 1,
      "pollType": "SINGLE_CHOICE",
      "title": "Poll1",
      "closeDelegateTime": 1484141013,
      "closeTime": 1484745813,
      "idCategory": 1,
      "pollContractAddr": "0x254dffcd3277c0b1660f6d42efbb754edababc2b",
      "delegateStatusAddr": "0xcc5f0a600fd9dc5dd8964581607e5cc0d22c5a78",
      "question": "Question 1",
      "options": [
        {
          "answer": "Option1",
          "ballot": "0x0000000000000000000000000000000000000000000000000000000000000000",
          "result": "0"
        },
        {
          "answer": "Option2",
          "ballot": "0x0000000000000000000000000000000000000000000000000000000000000001",
          "result": "0"
        },
        {
          "answer": "Option3",
          "ballot": "0x0000000000000000000000000000000000000000000000000000000000000002",
          "result": "0"
        }
      ]
    }
  },
  "delegates": {
    "1": {
      "idDelegate": 1,
      "name": "Delegate1",
      "owner": "0x22d491bde2303f2f43325b2108d26f1eaba1e32b",
      "deleted": false
    }
  }
}
```

Indicating voter:

```
{
  "categories": {
    "1": {
      "idCategory": 1,
      "name": "Category1",
      "deleted": false,
      "delegateStatusAddr": "0x0aa93c07f8b74d9ae2f1498ed31df0e12ba78078",
      "delegationList": []
    }
  },
  "polls": {
    "1": {
      "idPoll": 1,
      "pollType": "SINGLE_CHOICE",
      "title": "Poll1",
      "closeDelegateTime": 1484136727,
      "closeTime": 1484741527,
      "idCategory": 1,
      "pollContractAddr": "0x254dffcd3277c0b1660f6d42efbb754edababc2b",
      "delegateStatusAddr": "0xcc5f0a600fd9dc5dd8964581607e5cc0d22c5a78",
      "question": "Question 1",
      "options": [
        {
          "answer": "Option1",
          "ballot": "0x0000000000000000000000000000000000000000000000000000000000000000",
          "result": "0"
        },
        {
          "answer": "Option2",
          "ballot": "0x0000000000000000000000000000000000000000000000000000000000000001",
          "result": "0"
        },
        {
          "answer": "Option3",
          "ballot": "0x0000000000000000000000000000000000000000000000000000000000000002",
          "result": "0"
        }
      ],
      "delegationList": [],
      "vote": {
        "time": 0,
        "total": 0,
        "ballots": []
      },
      "votingPower": "1"
    }
  },
  "delegates": {
    "1": {
      "idDelegate": 1,
      "name": "Delegate1",
      "owner": "0x22d491bde2303f2f43325b2108d26f1eaba1e32b",
      "deleted": false
    }
  }
}
```