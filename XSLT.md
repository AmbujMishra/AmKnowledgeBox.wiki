`http://stackoverflow.com/questions/12152519/removing-xml-nodes-using-xslt`

`http://stackoverflow.com/questions/14188119/remove-a-specific-xmlns-from-root-element-of-xml`

`Xpaths:`
`http://www.w3schools.com/xpath/xpath_syntax.asp`

`Try 1: Removing SOAP header`

`Input:`
`<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:urn="urn:enterprise.soap.sforce.com">`
   `<soapenv:Header>`
      `<urn:LoginScopeHeader>`
         `<urn:organizationId>var1</urn:organizationId>`
         `<!--Optional:-->`
         `<urn:portalId>var2</urn:portalId>`
      `</urn:LoginScopeHeader>`
   `</soapenv:Header>`
   `<soapenv:Body>`
      `<urn:login>`
         `<urn:username>var3</urn:username>`
         `<urn:password>var4</urn:password>`
      `</urn:login>`
   `</soapenv:Body>`
`</soapenv:Envelope>`


`XSL:`
`<?xml version="1.0" encoding="UTF-8"?>`
`<xsl:stylesheet version="1.0"`
`xmlns:xsl="http://www.w3.org/1999/XSL/Transform"`
`xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/"`
`xmlns:urn="urn:enterprise.soap.sforce.com">`
`<xsl:template match="/">`
    `<xsl:copy-of select="soapenv:Envelope/soapenv:Body"/>`
`</xsl:template>`
`</xsl:stylesheet>`

`Output:`
`<?xml version="1.0" encoding="UTF-8"?>`
`<soapenv:Body xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:urn="urn:enterprise.soap.sforce.com">`
   `<urn:login>`
      `<urn:username>var3</urn:username>`
      `<urn:password>var4</urn:password>`
   `</urn:login>`
`</soapenv:Body>`

`Try 2: Adding root node in given XML`

`Input:`
`<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:urn="urn:enterprise.soap.sforce.com">`
   `<soapenv:Header>`
      `<urn:LoginScopeHeader>`
         `<urn:organizationId>var1</urn:organizationId>`
         `<!--Optional:-->`
         `<urn:portalId>var2</urn:portalId>`
      `</urn:LoginScopeHeader>`
   `</soapenv:Header>`
   `<soapenv:Body>`
      `<urn:login>`
         `<urn:username>var3</urn:username>`
         `<urn:password>var4</urn:password>`
      `</urn:login>`
   `</soapenv:Body>`
`</soapenv:Envelope>`


`XSL:`
`<?xml version="1.0" encoding="UTF-8"?>`
`<xsl:stylesheet version="1.0"`
`xmlns:xsl="http://www.w3.org/1999/XSL/Transform"`
`xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/"`
`xmlns:urn="urn:enterprise.soap.sforce.com">`

`<xsl:template match="/">`
`<root>`
`<xsl:apply-templates select="@* | node()"/>`
`</root>`
`</xsl:template>`
`<xsl:template match="@* | node()">`
`<xsl:copy>`
        `<xsl:apply-templates select="@* | node()"/>`
    `</xsl:copy>`
`</xsl:template>`
`</xsl:stylesheet>`


`Output:`
`<?xml version="1.0" encoding="UTF-8"?>`
`<root xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:urn="urn:enterprise.soap.sforce.com">`
   `<soapenv:Envelope>`
      `<soapenv:Header>`
         `<urn:LoginScopeHeader>`
            `<urn:organizationId>var1</urn:organizationId>`
            `<!--Optional:-->`
            `<urn:portalId>var2</urn:portalId>`
         `</urn:LoginScopeHeader>`
      `</soapenv:Header>`
      `<soapenv:Body>`
         `<urn:login>`
            `<urn:username>var3</urn:username>`
            `<urn:password>var4</urn:password>`
         `</urn:login>`
      `</soapenv:Body>`
   `</soapenv:Envelope>`
`</root>`


`try 3: Removing particular Nodes and attributes`
`http://stackoverflow.com/questions/12152519/removing-xml-nodes-using-xslt`

`Input:`
`<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:urn="urn:enterprise.soap.sforce.com">`
   `<soapenv:Header>`
      `<urn:LoginScopeHeader>`
         `<urn:organizationId>var1</urn:organizationId>`
         `<!--Optional:-->`
         `<urn:portalId>var2</urn:portalId>`
      `</urn:LoginScopeHeader>`
   `</soapenv:Header>`
   `<soapenv:Body>`
      `<urn:login>`
         `<urn:username>var3</urn:username>`
         `<urn:password>var4</urn:password>`
      `</urn:login>`
   `</soapenv:Body>`
`</soapenv:Envelope>`

`<?xml version="1.0" encoding="utf-8"?>`
`<Rowset>`
    `<Columns>`
        `<Column Description="FirstName" MaxRange="1" MinRange="0" Name="FirstName" SQLDataType="12" SourceColumn="FirstName"/>`
        `<Column Description="LastName" MaxRange="1" MinRange="0" Name="LastName" SQLDataType="12" SourceColumn="LastName"/>`
        `<Column Description="Phone" MaxRange="1" MinRange="0" Name="Phone" SQLDataType="1" SourceColumn="Phone"/>`
    `</Columns>`
    `<Row>`
        `<FirstName>Michael</FirstName>`
        `<LastName>David</LastName>`
        `<Phone>1234567890</Phone>`
    `</Row>`
    `<Row>`
        `<FirstName>David</FirstName>`
        `<LastName>Michael</LastName>`
        `<Phone>01234567890</Phone>`
    `</Row>`
    `<Row>`
        `<FirstName>Yang</FirstName>`
        `<LastName>Christina</LastName>`
        `<Phone>2345678901</Phone>`
    `</Row>`
    `<Row>`
        `<FirstName>Grey</FirstName>`
        `<LastName>Meredith</LastName>`
        `<Phone>3456789012</Phone>`
    `</Row>`
    `<Row>`
        `<FirstName>David</FirstName>`
        `<LastName>Shepherd</LastName>`
        `<Phone>5678901234</Phone>`
    `</Row>`
`</Rowset>`
`XSL:`
`<xsl:stylesheet version="1.0" xmlns:xsl="http://www.w3.org/1999/XSL/Transform">`
`<xsl:output method="xml" indent="yes"/>`
`<xsl:strip-space elements="*" />`

`<xsl:template match="@*|node()">`
 `<xsl:copy>`
  `<xsl:apply-templates select="@*|node()"/>`
 `</xsl:copy>`
`</xsl:template>`

`<xsl:template match="Column[@SourceColumn='Phone']|Phone" />`

`</xsl:stylesheet>`

`</xsl:stylesheet>`
`Output:`
`<?xml version="1.0" encoding="UTF-8"?>`
`<Rowset>`
   `<Columns>`
      `<Column Description="FirstName" MaxRange="1" MinRange="0" Name="FirstName" SQLDataType="12" SourceColumn="FirstName" />`
      `<Column Description="LastName" MaxRange="1" MinRange="0" Name="LastName" SQLDataType="12" SourceColumn="LastName" />`
   `</Columns>`
   `<Row>`
      `<FirstName>Michael</FirstName>`
      `<LastName>David</LastName>`
   `</Row>`
   `<Row>`
      `<FirstName>David</FirstName>`
      `<LastName>Michael</LastName>`
   `</Row>`
   `<Row>`
      `<FirstName>Yang</FirstName>`
      `<LastName>Christina</LastName>`
   `</Row>`
   `<Row>`
      `<FirstName>Grey</FirstName>`
      `<LastName>Meredith</LastName>`
   `</Row>`
   `<Row>`
      `<FirstName>David</FirstName>`
      `<LastName>Shepherd</LastName>`
   `</Row>`
`</Rowset>`


`input:`

`xsl:`

`output:`
