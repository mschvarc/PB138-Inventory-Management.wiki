```xml
<root> (may not be even there, shipments or sales would be root then - TBD)
  <shipments> OR <sales> (always only one in file)
    <item> (0...n items)
      <ean>EAN</ean> (required, number)
      <name>NAME</name> (required, string)
      <alertThreshold>THRESHOLD</alertThreshold> (optional, number)
      <unit>UNIT</unit> (required, string)
      <category>
        <name>NAME</name> (required, string)
        <description>DESCRIPTION</description> (required, string)
      </category>
      <amount>AMOUNT</amount> (required, int, how much was actually shiped / sold)
      <date>
        <year></year> (required, int)
        <month></month> (required, int, 1-12)
        <day></day> (required, int, 1-31)
      </date> 
    </item>
  </shipments>
</root>
```