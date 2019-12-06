BSの呼び出しで使われているJavaクラス「BusinessServiceDispatcher」には、
下記二つのメソッドが存在しまして、削除の場合はちょっと特殊で①を使うとエラーになってしまうので、②のほうを使用しべきです。

//メソッド①
public static BusinessServiceInstance execute(BusinessServiceInstance instance, boolean checkSecurity) {
　　Document resultDoc = execute(instance.getDocument(), checkSecurity);
　　//↑↑請求削除の場合、executeの戻り値がNULLになる。

　　return new BusinessServiceInstance(instance.getBusinessServiceInfo(), resultDoc); }

//メソッド②
public static Document execute(Document request, boolean checkSecurity) {
　　BusinessServiceDispatcher newMe = new BusinessServiceDispatcher();
　　return newMe.instanceExecute(request, checkSecurity); }

■実装例
BusinessServiceInstance bs = BusinessServiceInstance.create("Y-CILBBLLPDelete");
bs.set("accountId", "9800740803");
bs.set("billId", "980645044866");
