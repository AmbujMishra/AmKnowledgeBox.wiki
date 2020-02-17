**XML to CSV Conversion:**

`Sample Request:`
`<?xml version="1.0" encoding="UTF-8"?>`
`<ns0:Sub xmlns:ns0="http://test">`
   `<ID>test</ID>`
   `<Class>TX</Class>`
   `<DataRecords>`
      `<Data id="1001">test1,test2</Data>`
      `<Data id="1002">test3,test4</Data>`
   `</DataRecords>`
`</ns0:Sub>`


`import com.sap.gateway.ip.core.customdev.util.Message;`
`import groovy.util.XmlSlurper;`

`def Message processData(Message message) {`
   
 	`def bodyStr =   message.getBody(java.lang.String)`
	`def dr = new XmlSlurper().parseText(bodyStr)`
	`def String f = ""`
	`def Integer count=0`
	
	`dr.DataRecords.Data.each {Data-> (f=f+Data.@id+','+Data.text()+'\n')`
	    `count++`
	`}`
	
	`message.setBody(f)`
	`message.setHeader("record_count8",String.format("%08d", count)) //formatting- add left pad 0 to count(total 8 characters)`
	`message.setHeader("record_count7",count.toString().padRight(7)) //formatting -padding with spaces, total 7 character`
	`return message`

`}`

**Output:**

record_count8:00000002

record_count7:2      

1001,test1,test2

1002,test3,test4