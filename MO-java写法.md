service对应关系
---------------------------------------------------
ACCOUNT                            C1    CILCACCP
METER                              C1    CILMMTRP
MTR CONFIG                         C1    CILMMTGP
PERSON                             C1    CILCPERP
PREMISE                            C1    CILCPRMP
SA                                 C1    CILCSVAP
SP                                 C1    CILCSPPP
SP/MTR HIST                        C1    CILMSMHP
--------------------------------------------------

java
package com.splwg.cm.domain.mo.maintenance;
/**
*@MaintenanceExtension(serviceNmae=CILCACCP)
*/
public class CmAccountMaintenanceExtension extends CmAccountMaintenanceExtension_Gen{
}