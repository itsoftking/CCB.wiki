xml
--开始<schema>
  <pageHeader type="group">
    <xType mapField="xType" dataType="string"> ---这个xType不需要在Field定义里要用
    <xCd mapField="xCd" dataType="string">
  </pageHeader>
  <pageBody type="group">
    <status mapField="STATUS" />        ---这个STATUS必须在Field定义里要用
  </pageBody>
--结束</schema>

java
/**
*@pageMaintenance (secured=false,service=DUMMY,
*body=@DataElement(contents={@DataField(name=STATUS)}),
*actions ={"read"},
*header={@DataField(name=xType,overrideFieldName=XPARM1)
*       ,@DataField(name=xCd,overrideFieldName=XPARM1)
*       },
*headerFields={@DataField(name=xType,overrideFieldName=XPARM1)
*              ,@DataField(name=xCd,overrideFieldName=XPARM1),
*modules={"foundation"})
*/
public class CmcheckNameService extends CmcheckNameService_Gen{
}