## The issue
By default, CSV exports go through a filter to be converted into UTF-16 LE so they can be read by Windows Excel. This means that if you try opening your CSV in non-Excel applications, it can be hard to read it.
This filter is defined through Registry settings. Via the [EMu documentation](https://help.emu.axiell.com/v5.1/en/Topics/Common/Reports%20Registry%20entry.htm?Highlight=registry%20filter):
> [Filter](https://help.emu.axiell.com/v5.1/en/Topics/Common/Reports%20Registry%20entry.htm?Highlight=registry%20filter#) - define a filter that needs to run before sending the report output to the client

## The solution

If you would like to disable that filter so that your exports are converted directly into UTF-8, all you have to do is go to the Registry module and verify the following settings:

```
|Key1  |Key2   |Key3   |Key4  |Key5      |Value     |
|------|-------|-------|------|----------|----------|
|System|Setting|Reports|Filter|Export CSV|utfconvert|
```

In our example above, to *disable* the `utfconvert` filter (and have the output sent in UTF-8), remove it from the `Value` field and save your changes.

## EMu versions tested
- 5.1