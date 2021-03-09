​import groovy.xml.XmlUtil
def fn="101"

def xmltest ='<MessageProcessingLogs><MessageProcessingLog><Status>COMPLETED</Status><ApplicationMessageId></ApplicationMessageId></MessageProcessingLog><MessageProcessingLog><Status>COMPLETED</Status><ApplicationMessageId>101</ApplicationMessageId></MessageProcessingLog></MessageProcessingLogs>'

def mpl = new XmlSlurper().parseText(xmltest);

mpl.MessageProcessingLog.findAll{ it.ApplicationMessageId.text() == ''}.replaceNode {}

def status = mpl.'**'.find{ MessageProcessingLog-> MessageProcessingLog.ApplicationMessageId.text() == fn && MessageProcessingLog.Status.text() =='COMPLETED'}

def ret ="<result><status>FALSE</status></result>"

if(status!= null && status.size() > 0)
 ret ="<result><status>TRUE</status></result>"


println status.ApplicationMessageId.text()
println ret
println XmlUtil.serialize(mpl)


Output:
101
<result><status>TRUE</status></result>
<?xml version="1.0" encoding="UTF-8"?><MessageProcessingLogs>
  <MessageProcessingLog>
    <Status>COMPLETED</Status>
    <ApplicationMessageId>101</ApplicationMessageId>
  </MessageProcessingLog>
</MessageProcessingLogs>