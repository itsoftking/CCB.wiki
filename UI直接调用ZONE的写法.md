function printFP(){
  var loginName = "";
  var parm = {ZONE_CD:'CM-BXUSER', F1_VALUE:'CM_YHM'};
  var ret = main.doPageRead('FWLZDEXP', parm);
  if(ret.ROW_CNT > 0){
    var loginName =  ret.lists.DE.list[0].lists.DE_VAL.list[0].COL_VALUE;
  } 
}