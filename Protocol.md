### Execute command

#### Request

```
{
  cmd: 'execute',
  data: {
    name: string,
    lines: [string],
    execute: boolean
  }
}
```

- **name**: Section name
- **lines**: Section content
- **execute**: Execute this section

#### Response

```
{
  status: "Done" | string;
}
```

- **status**: "Done" if success or the error message in case of an error

> [!IMPORTANT]  
> The json encoded string must end with a newline `\n`
