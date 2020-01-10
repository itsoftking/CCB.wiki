java

import com.splwg.base.support.context.Session;
import com.splwg.base.support.context.SessionHolder;
/**
*bs头这里略
*/
public class CmTransferFile extends CmTransferFile_Gen{
------略--------
Session session = SessionHolder.getSession（）；
PreparedStatement stm = session.createPreparedStatement（SQL）；
SQLResultRow row = stm.firstRow();
------略--------
}
