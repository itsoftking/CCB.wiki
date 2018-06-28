/**
 * CmBillRecalculationService.java
 *
 * © 2014 Accenture. All Rights Reserved.
 * The trademarks used in these materials are the properties of their respective owners.
 * This work is protected by copyright law and contains valuable trade secrets and 
 * confidential information.
 */
package com.splwg.cm.domain.businessservice.bill;

import java.math.BigInteger;

import com.splwg.base.api.datatypes.DateTime;
import com.splwg.base.api.service.DataElement;
import com.splwg.base.api.service.PageBody;
import com.splwg.base.api.service.PageHeader;
import com.splwg.base.api.service.ServiceExecutionPolicy;
import com.splwg.base.domain.security.user.User_Id;
import com.splwg.base.support.grid.GridWorkAbortedException;
import com.splwg.base.support.service.PageChangeService;
import com.splwg.base.web.common.XMLToPageBodyMapper;
import com.splwg.ccb.api.lookup.DocumentTypeLookup;
import com.splwg.ccb.domain.billing.bill.entity.Bill;
import com.splwg.ccb.domain.billing.bill.entity.Bill_DTO;
import com.splwg.ccb.domain.billing.bill.entity.Bill_Id;
import com.splwg.ccb.domain.billing.billSegment.entity.BillSegment;
import com.splwg.ccb.domain.billing.billSegment.entity.BillSegment_DTO;
import com.splwg.ccb.domain.billing.billSegment.entity.BillSegment_Id;
import com.splwg.ccb.domain.customerinfo.serviceAgreement.entity.ServiceAgreement;
import com.splwg.ccb.domain.customerinfo.serviceAgreement.entity.ServiceAgreement_DTO;
import com.splwg.ccb.domain.customerinfo.serviceAgreement.entity.ServiceAgreement_Id;
import com.splwg.cm.domain.util.CmDateFormat;
import com.splwg.cm.domain.util.CmMoneyUtils;
import com.splwg.shared.common.ApplicationError;
import com.splwg.shared.common.ServerMessage;
import com.splwg.shared.logging.Logger;
import com.splwg.shared.logging.LoggerFactory;

/**
 * 
 * BusinessService - X-DUMMY
 * 
 * @author dummy
 * 
 * @PageMaintenance (secured = false, service = DUMMY, 
 *      body = @DataElement (contents = { @DataField (name = MESSAGE_CAT_NBR)
 *                                        , @DataField (name = MESSAGE_NBR)
 *                                        , @DataField (name = EXP_MSG)
 *                                        , @DataField (name = XIRESULT)}),
 *      actions = { "read"},
 *      header = { @DataField (name = ACTION_FLG)
 *               , @DataField (name = BILL_ID)
 *               , @DataField (name = VERSION)
 *               , @DataField (name = BSEG_ID)
 *               , @DataField (name = SA_ID)
 *               , @DataField (name = CAN_RSN_CD)
 *               , @DataField (name = END_DT)
 *               , @DataField (name = ACCOUNTING_DT)
 *               , @DataField (name = BILL_DT)
 *               
 *      },
 *      headerFields = { @DataField (name = ACTION_FLG)
 *                     , @DataField (name = BILL_ID)
 *                     , @DataField (name = VERSION)
 *                     , @DataField (name = BSEG_ID)
 *                     , @DataField (name = SA_ID)
 *                     , @DataField (name = CAN_RSN_CD)
 *                     , @DataField (name = END_DT)
 *                     , @DataField (name = ACCOUNTING_DT)
 *                     , @DataField (name = BILL_DT)
 *                     
 *      },
 *      modules = { "foundation"})
 */
public class CmBillRecalculationService extends CmBillRecalculationService_Gen {

	private static Logger logger = LoggerFactory.getLogger(CmBillRecalculationService.class);

	private String serviceName;
	private StringBuffer xmlTemplate;

	/**
	 * read
	 * 
	 * @param pageHeader pageHeader
	 * @see com.splwg.base.support.pagemaintenance.QueryPageMaintenance#read(com.splwg.base.api.service.PageHeader)
	 */
	@Override
	protected DataElement read(PageHeader pageHeader) throws ApplicationError {

		long startTime = System.currentTimeMillis();
		logger.info("read started");

		String billId = "";
		DataElement body = new DataElement();

		try {
			PageBody pageBody = new PageBody();

			// set serviceName, xmlTemplate
			retrieveServiceNameAndXmlTemplate(pageHeader);

			if (serviceName == null || xmlTemplate == null) {
				// localActionFlag値設定エラー
				body.put(STRUCTURE.MESSAGE_CAT_NBR, BigInteger.ZERO);
				body.put(STRUCTURE.MESSAGE_NBR, BigInteger.ZERO);
				body.put(STRUCTURE.EXP_MSG, "localActionFlag is not set");
				body.put(STRUCTURE.XIRESULT, 9);
				return body;
			}

			// add XML Header and Footer
			xmlTemplate.insert(0, "<?xml version=\"1.0\" ?>\n<pageBody>");
			xmlTemplate.append("</pageBody>");

			// 実行PageBody作成
			final String xml = xmlTemplate.toString();
			logger.info(String.format("#debug[: %s", xml));
			pageBody = (PageBody) XMLToPageBodyMapper.toPageBody(xml, serviceName);
			pageBody.getActionFlags().add("C");
			// 処理実行
			PageBody result = PageChangeService.execute(serviceName, null, pageBody, ServiceExecutionPolicy.FULLY_SECURED_INTERNAL);
			// エラー判定
			body = createErrorBody(body, result, billId);

		} catch (ApplicationError e) {
			body = createErrorBody(body, e, e.getServerMessage(), billId, e.getClass());
		} catch (GridWorkAbortedException e) {
			body = createErrorBody(body, e, e.getServerMessage(), billId, e.getClass());
		} catch (Exception e) {
			body = createErrorBody(body, e, null, billId, e.getClass());
		}
		logger.info(String.format("read ended (%d ms)", (System.currentTimeMillis() - startTime)));

		return body;
	}

	/**
	 * エラー時のPageBodyを作成します
	 * @param body DataElement
	 * @param result 処理結果
	 * @param billId 請求ID
	 * @return DataElement
	 */
	private DataElement createErrorBody(DataElement body, PageBody result, String billId) {

		if (result.getAttributes() != null && result.getAttributes().containsKey("MESSAGE_CAT_NBR") && result.getAttributes().containsKey("MESSAGE_NBR")) {
			BigInteger msgCatNer = (BigInteger) result.getAttributes().get("MESSAGE_CAT_NBR");
			BigInteger msgNbr = (BigInteger) result.getAttributes().get("MESSAGE_NBR");
			if (msgCatNer != BigInteger.ZERO && msgNbr != BigInteger.ZERO) {
				logger.info(String.format("%s:%d(%d)%s", "not Exception", msgCatNer.intValue(), msgNbr.intValue(), (String) result.getAttributes().get("EXP_MSG")));
				body.put(STRUCTURE.MESSAGE_CAT_NBR, msgCatNer);
				body.put(STRUCTURE.MESSAGE_NBR, msgNbr);
				body.put(STRUCTURE.EXP_MSG, (String) result.getAttributes().get("EXP_MSG"));
				body.put(STRUCTURE.XIRESULT, 2);
			}
		}

		return body;
	}

	/**
	 * エラー時のPageBodyを作成します
	 * @param body DataElement
	 * @param serverMessage serverメッセージ
	 * @param billId 請求ID
	 * @param clazz 
	 * @return DataElement
	 */
	private DataElement createErrorBody(DataElement body, Throwable t, ServerMessage serverMessage, String billId, Class<? extends Exception> clazz) {
		logger.info(String.format(createErrorMessage(t, serverMessage) + " billId = %s", billId));
		t.printStackTrace();
		if (serverMessage == null) {
			body.put(STRUCTURE.MESSAGE_CAT_NBR, BigInteger.valueOf(9L));
			body.put(STRUCTURE.MESSAGE_NBR, BigInteger.valueOf(9L));
			body.put(STRUCTURE.EXP_MSG, t.getMessage());
			body.put(STRUCTURE.XIRESULT, BigInteger.ONE);
		} else {
			body.put(STRUCTURE.MESSAGE_CAT_NBR, serverMessage.getCategory());
			body.put(STRUCTURE.MESSAGE_NBR, serverMessage.getNumber());
			body.put(STRUCTURE.EXP_MSG, serverMessage.getMessageText());
			body.put(STRUCTURE.XIRESULT, BigInteger.ONE);
		}
		return body;
	}

	/**
	 * serviceNameを取得します。
	 * @param localActionFlag
	 * @return retrieveServiceName
	 */
	private void retrieveServiceNameAndXmlTemplate(PageHeader pageHeader) {
		String localActionFlag = pageHeader.get(STRUCTURE.HEADER.ACTION_FLG).toString();

		String billDt = CmDateFormat.toString(pageHeader.get(STRUCTURE.HEADER.BILL_DT));
		String billId = pageHeader.getString(STRUCTURE.HEADER.BILL_ID.getName());
		String version = toString(pageHeader.getInteger(STRUCTURE.HEADER.VERSION.getName()));
		String saId = pageHeader.getString(STRUCTURE.HEADER.SA_ID.getName());
		String bsegId = pageHeader.getString(STRUCTURE.HEADER.BSEG_ID.getName());
		String statChgDttm = CmDateFormat.toString(DateTime.getSystemDateTime());

		if ("O".equals(localActionFlag)) {
			// オープン(差替)
			serviceName = "CILBBLLP";
			xmlTemplate = createPageBodyTypeBill(billId, "C", version);
			xmlTemplate = xmlTemplate.append(createPageBodyTypeActionCompleteSw(billId, "", false, true, "1"));
		} else if ("C".equals(localActionFlag)) {
			// 完了
			serviceName = "CILBBLLP";
			xmlTemplate = createPageBodyTypeBill(billId, "P", version);
			xmlTemplate = xmlTemplate.append(createPageBodyTypeActionCompleteSw(billId, billDt, true, false, "0"));
		} else if ("R".equals(localActionFlag)) {
			// 再計算
			serviceName = "CILBSEGP";
			xmlTemplate = createPageBodyTypeActionCompleteSwBsegTypeReSeikyu(pageHeader, saId, billId, bsegId, statChgDttm, version);
		} else if ("K".equals(localActionFlag)) {
			// 確定
			serviceName = "CILBSEGP";
			xmlTemplate = createPageBodyTypeActionCompleteSwBsegTypeKakutei(pageHeader, saId, billId, bsegId, statChgDttm, version);
		} else {
			serviceName = null;
			xmlTemplate = null;
		}
	}

	/**
	 * ログ出力用エラー文言作成
	 * @param clazz 
	 * @param s ServerMessage
	 * @return ログ出力用エラー文
	 */
	private String createErrorMessage(Throwable t, ServerMessage s) {
		if (s == null)
			return String.format("%s: %s", t.getClass().getSimpleName(), t.getMessage());
		return String.format("%s:%d(%d)%s", t.getClass().getSimpleName(), s.getCategory().intValue(), s.getNumber().intValue(), s.getMessageText());
	}

	/**
	 * オープン・完了pageBody作成(請求情報に関係するXML文)
	 * @param billId 請求ID
	 * @param billStatFlg 請求ステータス
	 * @param version 画面参照時、請求バージョン
	 * @return pageBody(請求情報に関係するXML文)
	 */
	private StringBuffer createPageBodyTypeBill(String billId, String billStatFlg, String version) {

		StringBuffer xmlTemplate = new StringBuffer();

		// 請求情報取得
		Bill_DTO dto = new Bill_Id(billId).getEntity().getDTO();

		// 初期設定
		String billCycCd = "";
		if (dto.getBillCycleScheduleId() != null && dto.getBillCycleScheduleId().getBillCycle() != null) {
			// 請求サイクルID取得
			billCycCd = dto.getBillCycleScheduleId().getBillCycle().getId().getIdValue();
		}
		String winStartDt = "";
		if (dto.getBillCycleScheduleId() != null) {
			// ウィンドウ開始日取得
			winStartDt = CmDateFormat.toString(dto.getBillCycleScheduleId().getWindowStartDate());
		}
		String acctId = dto.getAccountId().getIdValue();
		String billDt = CmDateFormat.toString(dto.getBillDate());
		String dueDt = CmDateFormat.toString(dto.getDueDate());
		String creDttm = CmDateFormat.toString(dto.getCreationDateTime());
		String completeDttm = CmDateFormat.toString(dto.getCompletedDatetime());
		String latePayChargeDt = CmDateFormat.toString(dto.getLatePaymentChargeDate());
		String nextCrRvwDt = CmDateFormat.toString(dto.getNextCreditReviewDate());
		String crNoteFrBillId = toString(dto.getCrNoteFromBillId());
		String altBillId = toString(dto.getSeqBillNumber());
		String apayCreDt = CmDateFormat.toString(dto.getAutopayCreationDate());
		String apayAmt = CmMoneyUtils.toString(dto.getAutopayAmount());
		String apayStopUserId = toString(dto.getAutopayStopUserId());
		String apayStopDttm = CmDateFormat.toString(dto.getAutopayStopDateTime());
		String apayStopAmt = CmMoneyUtils.toString(dto.getAutopayStopAmount());
		String apayStopCreDt = CmDateFormat.toString(dto.getAutopayStopCreationDate());
		String docId = dto.getDocumentId();
		String docTypeFlg = toString(dto.getDocumentType());
		String offcycBgenId = dto.getOffCycleBillGeneratorId();
		String billSign = dto.getBillSignature();
		String ilmDt = CmDateFormat.toString(dto.getIlmDate());

		// 標準の請求画面:デバッグモードでDebug controlのClient Dataをチェックすると表示される項目
		// XML作成
		xmlTemplate.append("<field name=\"DEFAULT_FOR_FLG\"></field>");
		// 請求ID
		xmlTemplate.append("<field name=\"BILL_ID\">").append(billId).append("</field>");
		// 請求サイクル
		xmlTemplate.append("<field name=\"BILL_CYC_CD\">").append(billCycCd).append("</field>");
		// ウィンドウ開始日
		xmlTemplate.append("<field name=\"WIN_START_DT\">").append(winStartDt).append("</field>");
		// アカウントID
		xmlTemplate.append("<field name=\"ACCT_ID\">").append(acctId).append("</field>");
		// 請求ステータス
		xmlTemplate.append("<field name=\"BILL_STAT_FLG\">").append(billStatFlg).append("</field>");
		// B 請求 C1-BillLite
		xmlTemplate.append("<field name=\"BILL_DT\">").append(billDt).append("</field>");
		// B 支払期日 C1-BillLite
		xmlTemplate.append("<field name=\"DUE_DT\">").append(dueDt).append("</field>");
		// B 作成日時 C1-BillLite
		xmlTemplate.append("<field name=\"CRE_DTTM\">").append(creDttm).append("</field>");
		// 完了日時 C1-BillLite
		xmlTemplate.append("<field name=\"COMPLETE_DTTM\">").append(completeDttm).append("</field>");
		// 遅延割増金 C1-BillLite
		xmlTemplate.append("<field name=\"LATE_PAY_CHARGE_SW\">false</field>");
		// 遅延割増金日付 C1-BillLite
		xmlTemplate.append("<field name=\"LATE_PAY_CHARGE_DT\">").append(latePayChargeDt).append("</field>");
		// 再オープンの許可 C1-BillLite
		xmlTemplate.append("<field name=\"ALLOW_REOPEN_SW\">true</field>");
		// 次の与信検討日 C1-BillLite
		xmlTemplate.append("<field name=\"NEXT_CR_RVW_DT\">").append(nextCrRvwDt).append("</field>");
		// 請求IDからの与信ノート C1-BillLite
		xmlTemplate.append("<field name=\"CR_NOTE_FR_BILL_ID\">").append(crNoteFrBillId).append("</field>");
		// シーケンス請求番号 C1-BillLite
		xmlTemplate.append("<field name=\"ALT_BILL_ID\">").append(altBillId).append("</field>");
		// 自動支払作成日 C1-BillLite
		xmlTemplate.append("<field name=\"APAY_CRE_DT\">").append(apayCreDt).append("</field>");
		// 自動支払金額 C1-BillLite
		xmlTemplate.append("<field name=\"APAY_AMT\">").append(apayAmt).append("</field>");
		// 自動支払停止ユーザーID C1-BillLite
		xmlTemplate.append("<field name=\"APAY_STOP_USER_ID\">").append(apayStopUserId).append("</field>");
		// 自動支払停止日時 C1-BillLite
		xmlTemplate.append("<field name=\"APAY_STOP_DTTM\">").append(apayStopDttm).append("</field>");
		// 自動支払停止金額 C1-BillLite
		xmlTemplate.append("<field name=\"APAY_STOP_AMT\">").append(apayStopAmt).append("</field>");
		// 自動支払停止作成日 C1-BillLite
		xmlTemplate.append("<field name=\"APAY_STOP_CRE_DT\">").append(apayStopCreDt).append("</field>");
		// アーカイブ済 C1-BillLite
		xmlTemplate.append("<field name=\"ARCHIVE_SW\">false</field>");
		// 文書番号 C1-BillLite
		xmlTemplate.append("<field name=\"DOC_ID\">").append(docId).append("</field>");
		// 文書タイプ C1-BillLite
		xmlTemplate.append("<field name=\"DOC_TYPE_FLG\">").append(docTypeFlg).append("</field>");
		// オフ・サイクル請求生成ID C1-BillLite
		xmlTemplate.append("<field name=\"OFFCYC_BGEN_ID\">").append(offcycBgenId).append("</field>");
		// Digitial Bill Signature C1-BillLite
		xmlTemplate.append("<field name=\"BILL_SIGN\">").append(billSign).append("</field>");
		// / ILM Date
		xmlTemplate.append("<field name=\"ILM_DT\">").append(ilmDt).append("</field>");
		// ILM Archive Switch
		xmlTemplate.append("<field name=\"ILM_ARCH_SW\">false</field>");
		// バージョン
		xmlTemplate.append("<field name=\"VERSION\">").append(version).append("</field>");

		return xmlTemplate;
	}

	/**
	 * オープン・完了pageBody作成(請求情報以外に関係するXML文)
	 * @param billId 請求ID
	 * @param obcBillDt 請求日2
	 * @param actionCompleteSw 完了処理フラグ
	 * @param actionReopenSw  オープン処理フラグ
	 * @param nbrUmatItem 未照合項目の数
	 * @return pageBody(請求情報以外のXML文)
	 */
	private StringBuffer createPageBodyTypeActionCompleteSw(String billId, String obcBillDt, boolean actionCompleteSw, boolean actionReopenSw, String nbrUmatItem) {

		StringBuffer xmlTemplate = new StringBuffer();
		// 初期化
		String billInfo = "";
		String billStatus = "";
		String acctName = "";
		String beginningBal = "";
		String totalPayments = "";
		String totalAdjustments = "";
		String totalCorrections = "";
		String totalCurrChgs = "";
		String totalGenChg = "";
		String processnDt = "";
		String totalAmt = "";
		String retrievedBillId = "";
		String accountingDt = "";
		String umatAmt = "";
		String oiaTotalCurrChg = "";
		String fieldVal2 = "";
		String fieldVal5 = "";
		String fieldVal10 = "";
		// XML作成
		xmlTemplate.append("<field name=\"ACTION_GENERATE2_SW\">false</field>");
		xmlTemplate.append("<field name=\"ACTION_FREEZE2_SW\">false</field>");
		xmlTemplate.append("<field name=\"ACTION_COMPLETE2_SW\">false</field>");
		xmlTemplate.append("<field name=\"ACTION_REOPEN2_SW\">false</field>");
		xmlTemplate.append("<field name=\"ACTION_DELETE2_SW\">false</field>");

		xmlTemplate.append("<field name=\"ACTION_DSP_BL2_SW\">false</field>");
		// 請求IDの保存
		xmlTemplate.append("<field name=\"SAVE_BILL_ID\">").append(billId).append("</field>");
		xmlTemplate.append("<field name=\"ON_LINE_BILL_URL\"></field>");
		xmlTemplate.append("<field name=\"BILPRT_PLATFORM_FLG\"></field>");
		xmlTemplate.append("<field name=\"REPORT_CD\"></field>");
		// 請求書情報
		xmlTemplate.append("<field name=\"BILL_INFO\">").append(billInfo).append("</field>");
		// 請求ステータス
		xmlTemplate.append("<field name=\"BILL_STATUS\">").append(billStatus).append("</field>");
		// アカウント名
		xmlTemplate.append("<field name=\"ACCT_NAME\">").append(acctName).append("</field>");
		// 期首残高
		xmlTemplate.append("<field name=\"BEGINNING_BAL\">").append(beginningBal).append("</field>");
		// 支払合計
		xmlTemplate.append("<field name=\"TOTAL_PAYMENTS\">").append(totalPayments).append("</field>");
		// 調整合計
		xmlTemplate.append("<field name=\"TOTAL_ADJUSTMENTS\">").append(totalAdjustments).append("</field>");
		// 訂正合計
		xmlTemplate.append("<field name=\"TOTAL_CORRECTIONS\">").append(totalCorrections).append("</field>");
		// 訂正合計
		xmlTemplate.append("<field name=\"TOTAL_CURR_CHGS\">").append(totalCurrChgs).append("</field>");
		xmlTemplate.append("<field name=\"ENDING_BAL\"></field>");// 0.00
		xmlTemplate.append("<field name=\"TOTAL_COM_REBILL\"></field>");// 0.00
		xmlTemplate.append("<field name=\"TOTAL_COM_CANCEL\"></field>");// 0.00
		xmlTemplate.append("<field name=\"TOT_AFT_COMPLETION\"></field>");// 0.00
		xmlTemplate.append("<field name=\"MESSAGE_CAT_NBR\"></field>");// 0
		xmlTemplate.append("<field name=\"MESSAGE_NBR\"></field>");// 0
		xmlTemplate.append("<field name=\"EXP_MSG\"></field>");

		xmlTemplate.append("<field name=\"BSEG_STATUS_INFO\"></field>");
		xmlTemplate.append("<field name=\"CREDIT_NOTE_MSG\"></field>");
		xmlTemplate.append("<field name=\"CORR_NOTE_MSG_1\"></field>");
		xmlTemplate.append("<field name=\"CORR_NOTE_MSG_2\"></field>");
		// 生成済料金合計
		xmlTemplate.append("<field name=\"TOT_GEN_CHG\">").append(totalGenChg).append("</field>");
		xmlTemplate.append("<field name=\"LATEST_BILL_SW\">true</field>");
		xmlTemplate.append("<field name=\"FRZ_CNC_POP_UP_MSG\"></field>");
		// 処理日
		xmlTemplate.append("<field name=\"PROCESS_DT\">").append(processnDt).append("</field>");
		xmlTemplate.append("<field name=\"AUTO_PAY_MSG\"></field>");
		xmlTemplate.append("<field name=\"ARCHIVE_MSG\"></field>");
		xmlTemplate.append("<field name=\"CM_WRK_FLD\"></field>");
		// 合計金額
		xmlTemplate.append("<field name=\"TOTAL_AMT\">").append(totalAmt).append("</field>");
		xmlTemplate.append("<field name=\"SA_TYPE_INFO\"></field>");
		xmlTemplate.append("<field name=\"C1_ALLOW_VAL_SW\">false</field>");
		xmlTemplate.append("<field name=\"C1_VAL_SCR_CD\"></field>");
		xmlTemplate.append("<field name=\"RETRIEVE_SW\">false</field>");
		xmlTemplate.append("<field name=\"RETRIEVE_FILTER\"></field>");
		// RETRIEVED_BILL_I
		xmlTemplate.append("<field name=\"RETRIEVED_BILL_ID\">").append(retrievedBillId).append("</field>");
		xmlTemplate.append("<field name=\"SA_FILTER_FLG\">ALL</field>");
		xmlTemplate.append("<field name=\"BS_STAT_FILTER_FLG\">ALL</field>");
		xmlTemplate.append("<field name=\"ADDRESS1\"></field>");
		xmlTemplate.append("<field name=\"CITY\"></field>");
		xmlTemplate.append("<field name=\"POSTAL\"></field>");
		xmlTemplate.append("<field name=\"CIS_DIVISION\"></field>");

		xmlTemplate.append("<field name=\"SA_TYPE_CD\"></field>");
		xmlTemplate.append("<field name=\"GEO_TYPE_CD\"></field>");
		xmlTemplate.append("<field name=\"GEO_VAL\"></field>");
		xmlTemplate.append("<field name=\"ACTION_GENERATE_SW\">false</field>");
		xmlTemplate.append("<field name=\"ACTION_FREEZE_SW\">false</field>");
		// 完了処理フラグ
		xmlTemplate.append("<field name=\"ACTION_COMPLETE_SW\">").append(String.valueOf(actionCompleteSw)).append("</field>");
		xmlTemplate.append("<field name=\"ACTION_FRZ_CMPL_SW\">false</field>");
		// オープン処理フラグ
		xmlTemplate.append("<field name=\"ACTION_REOPEN_SW\">").append(String.valueOf(actionReopenSw)).append("</field>");
		xmlTemplate.append("<field name=\"ACTION_DELETE_SW\">false</field>");
		xmlTemplate.append("<field name=\"ACTION_DSP_BL_SW\">false</field>");
		xmlTemplate.append("<field name=\"ACTION_CR_NOTE_SW\">false</field>");
		xmlTemplate.append("<field name=\"ACTION_CAN_FRZN_SW\">false</field>");
		xmlTemplate.append("<field name=\"ACTION_STP_APAY_SW\">false</field>");

		xmlTemplate.append("<field name=\"ACTION_WO_SW\">false</field>");
		xmlTemplate.append("<field name=\"ACTION_REV_WO_SW\">false</field>");
		xmlTemplate.append("<field name=\"ACTION_CANCEL_SW\">false</field>");
		xmlTemplate.append("<field name=\"ACTION_CORR_NOTE_SW\">false</field>");
		xmlTemplate.append("<field name=\"ACTION_UNDO_CORR_SW\">false</field>");
		xmlTemplate.append("<field name=\"HIDE_FREEZE_SW\">false</field>");

		xmlTemplate.append("<field name=\"HIDE_COMPLETE_SW\">false</field>");
		xmlTemplate.append("<field name=\"HIDE_FRZ_CMPL_SW\">true</field>");
		xmlTemplate.append("<field name=\"HIDE_STP_APAY_SW\">true</field>");
		xmlTemplate.append("<field name=\"HIDE_WRITE_OFF_SW\">Y</field>");
		xmlTemplate.append("<field name=\"HIDE_REV_WO_SW\">Y</field>");
		xmlTemplate.append("<field name=\"HIDE_CANCEL_SW\">Y</field>");

		xmlTemplate.append("<field name=\"PROT_GENERATE_SW\">true</field>");
		xmlTemplate.append("<field name=\"PROT_FREEZE_SW\">true</field>");
		xmlTemplate.append("<field name=\"PROT_COMPLETE_SW\">true</field>");
		xmlTemplate.append("<field name=\"PROT_FRZ_CMPL_SW\">true</field>");
		xmlTemplate.append("<field name=\"PROT_REOPEN_SW\">false</field>");
		xmlTemplate.append("<field name=\"PROT_DELETE_SW\">true</field>");

		xmlTemplate.append("<field name=\"PROT_CR_NOTE_SW\">true</field>");
		xmlTemplate.append("<field name=\"PROT_CAN_FRZN_SW\">false</field>");
		xmlTemplate.append("<field name=\"PROT_STP_APAY_SW\">true</field>");
		xmlTemplate.append("<field name=\"PROT_CORR_NOTE_SW\">true</field>");
		xmlTemplate.append("<field name=\"PROT_UNDO_CORR_SW\">true</field>");
		xmlTemplate.append("<field name=\"ACTION_BS_GEN_SW\">false</field>");

		xmlTemplate.append("<field name=\"ACTION_BS_FRZ_SW\">false</field>");
		xmlTemplate.append("<field name=\"ACTION_BS_DEL_SW\">false</field>");
		xmlTemplate.append("<field name=\"ACTION_BS_RBLF_SW\">false</field>");
		xmlTemplate.append("<field name=\"ACTION_BS_CAN_SW\">false</field>");
		xmlTemplate.append("<field name=\"ACTION_BS_CRNT_SW\">false</field>");
		xmlTemplate.append("<field name=\"ERROR_SHOWN_SW\">false</field>");

		xmlTemplate.append("<field name=\"CUTOFF_DT\"></field>");
		// 会計日
		xmlTemplate.append("<field name=\"ACCOUNTING_DT\">").append(accountingDt).append("</field>");
		xmlTemplate.append("<field name=\"ALLOW_EST_SW\">false</field>");
		xmlTemplate.append("<field name=\"BILLING_OPT_SW\">false</field>");
		xmlTemplate.append("<field name=\"USE_OLD_INFO_SW\">false</field>");
		xmlTemplate.append("<field name=\"CAN_RSN_CD\"></field>");
		xmlTemplate.append("<field name=\"CAN_FRZN_MSG\"></field>");
		xmlTemplate.append("<field name=\"CREDIT_NOTE_CNT\"></field>");// 0
		xmlTemplate.append("<field name=\"OVRD_BILL_DT_SW\">true</field>");
		xmlTemplate.append("<field name=\"BILL_DT_OVRD_MSG\"></field>");
		// 請求日2
		xmlTemplate.append("<field name=\"OBC_BILL_DT\">").append(obcBillDt).append("</field>");
		xmlTemplate.append("<field name=\"SHOW_ACCTNG_DT_SW\">false</field>");
		xmlTemplate.append("<field name=\"CMPLTN_POP_UP_MSG\"></field>");
		xmlTemplate.append("<field name=\"SHOW_RESULT_SW\">false</field>");
		xmlTemplate.append("<field name=\"BSEG_INFO_1\"></field>");
		xmlTemplate.append("<field name=\"BSEG_INFO_2\"></field>");
		xmlTemplate.append("<field name=\"BSEG_INFO_3\"></field>");
		xmlTemplate.append("<field name=\"CURRENCY_CD\"></field>");// JPY
		xmlTemplate.append("<field name=\"EMAIL_LBL\"></field>");// Eメール・
		xmlTemplate.append("<field name=\"FAX_LBL\"></field>");// FAX電話
		xmlTemplate.append("<field name=\"COLL_TYPE\"></field>");// D

		xmlTemplate.append("<field name=\"OPEN_ITEM_SW\">true</field>");
		xmlTemplate.append("<field name=\"NBR_BAL_ITEM\"></field>");// 0
		xmlTemplate.append("<field name=\"BAL_AMT\"></field>");// 0.00
		xmlTemplate.append("<field name=\"NBR_UBAL_ITEM\"></field>");// 0
		xmlTemplate.append("<field name=\"UBAL_AMT\"></field>");// 0.00
		xmlTemplate.append("<field name=\"NBR_DISP_ITEM\"></field>");// 0
		xmlTemplate.append("<field name=\"DISP_AMT\"></field>");// 0.00
		// 未照合項目の数
		xmlTemplate.append("<field name=\"NBR_UMAT_ITEM\">").append(nbrUmatItem).append("</field>");
		// 未照合金額
		xmlTemplate.append("<field name=\"UMAT_AMT\">").append(umatAmt).append("</field>");
		xmlTemplate.append("<field name=\"OIA_TOTAL_ADJ\"></field>");// 0.00
		xmlTemplate.append("<field name=\"OIA_TOTAL_CORR\"></field>");// 0.00
		// 現行料金
		xmlTemplate.append("<field name=\"OIA_TOTAL_CURR_CHG\">").append(oiaTotalCurrChg).append("</field>");
		xmlTemplate.append("<field name=\"FIELD_NAME1\"></field>");// 請求要約
		xmlTemplate.append("<field name=\"FIELD_VAL1\"></field>");// 0.00
		xmlTemplate.append("<field name=\"FIELD_NAME2\"></field>");// 新規料金
		xmlTemplate.append("<field name=\"FIELD_VAL2\">").append(fieldVal2).append("</field>");
		xmlTemplate.append("<field name=\"FIELD_NAME3\"></field>");// 調整
		xmlTemplate.append("<field name=\"FIELD_VAL3\"></field>");// 0.00
		xmlTemplate.append("<field name=\"FIELD_NAME4\"></field>");// 訂正
		xmlTemplate.append("<field name=\"FIELD_VAL4\"></field>");// 0.00
		xmlTemplate.append("<field name=\"FIELD_NAME5\"></field>");// 合計
		xmlTemplate.append("<field name=\"FIELD_VAL5\">").append(fieldVal5).append("</field>");
		xmlTemplate.append("<field name=\"FIELD_NAME6\"></field>");// 要約の照合
		xmlTemplate.append("<field name=\"FIELD_VAL6\"></field>");// 0.00
		xmlTemplate.append("<field name=\"FIELD_NAME7\"></field>");// 貸借一致項目
		xmlTemplate.append("<field name=\"FIELD_VAL7\"></field>");// 0.00

		xmlTemplate.append("<field name=\"FIELD_NAME8\"></field>");// 貸借不一致項目
		xmlTemplate.append("<field name=\"FIELD_VAL8\"></field>");// 0.00
		xmlTemplate.append("<field name=\"FIELD_NAME9\"></field>");// 係争項目
		xmlTemplate.append("<field name=\"FIELD_VAL9\"></field>");// 0.00
		xmlTemplate.append("<field name=\"FIELD_NAME10\"></field>");// 未照合項目
		xmlTemplate.append("<field name=\"FIELD_VAL10\">").append(fieldVal10).append("</field>");
		xmlTemplate.append("<field name=\"ROWS_SELECTED_CNT\"></field>");// 0
		xmlTemplate.append("<field name=\"MSG_MORE_THAN_BS\"></field>");

		return xmlTemplate;
	}

	/**
	 * 再請求処理
	 * @param saId 契約ID
	 * @param billId 請求ID
	 * @param bsegId セグメントID
	 * @param statChgDttm ステータス変更日時
	 * @param bsegVersion 画面参照時、セグメントバージョン
	 * @return pageBody(再請求処理のXML文)
	 */
	private StringBuffer createPageBodyTypeActionCompleteSwBsegTypeReSeikyu(PageHeader pageHeader, String saId, String billId, String bsegId, String statChgDttm, String bsegVersion) {
		// 料金計算伝票再作成理由 canRsnCd
		String selectBillCanRsnCd = pageHeader.getString(STRUCTURE.HEADER.CAN_RSN_CD.getName());
		// 再請求
		return createPageBodyTypeActionCompleteSwBseg(pageHeader, saId, billId, bsegId, true, true, true, false, false, false, selectBillCanRsnCd, "50", statChgDttm, "確定可能", bsegVersion);
	}

	/**
	 * 確定処理
	 * @param saId 契約ID
	 * @param billId 請求ID
	 * @param bsegId セグメントID
	 * @param statChgDttm ステータス変更日時
	 * @param bsegVersion 画面参照時、セグメントバージョン
	 * @return pageBody(確定処理のXML文)
	 */
	private StringBuffer createPageBodyTypeActionCompleteSwBsegTypeKakutei(PageHeader pageHeader, String saId, String billId, String bsegId, String statChgDttm, String bsegVersion) {
		// 確定
		return createPageBodyTypeActionCompleteSwBseg(pageHeader, saId, billId, bsegId, false, false, false, true, true, true, "", "30", statChgDttm, "確定済", bsegVersion);
	}

	/**
	 * 再請求・確定処理
	 * @param saId 契約ID
	 * @param billId 請求ID
	 * @param bsegId セグメントID
	 * @param actionRebillSw ACTION_REBILL Switch
	 * @param protFreezeSw Disable Freeze Switch
	 * @param protGneerateSw Disable Generate Switch
	 * @param actionFreezeSw 確定Switch
	 * @param protInitSw Protect Initial Cancel Switch
	 * @param protRebillSw Protect Rebill Switch
	 * @param canRsnCd 取消事由
	 * @param bsegStatFlg BSEG_STAT_FLG
	 * @param statChgDttm ステータス変更日時
	 * @param bsegStatDesc 請求セグメント・ステータス名称
	 * @param bsegVersion 画面参照時、セグメントバージョン
	 * @return pageBody(請求セグメント処理のXML文)
	 */
	private StringBuffer createPageBodyTypeActionCompleteSwBseg(PageHeader pageHeader, String saId, String billId, String bsegId, boolean actionRebillSw, boolean protFreezeSw, boolean protGneerateSw,
			boolean actionFreezeSw, boolean protInitSw, boolean protRebillSw, String canRsnCd, String bsegStatFlg, String statChgDttm, String bsegStatDesc, String bsegVersion) {

		Bill billDate = new Bill_Id(billId).getEntity();
		Bill_DTO billDto = billDate.getDTO();

		// 取得KEY
		BillSegment billSegmentDate = new BillSegment_Id(bsegId).getEntity();
		BillSegment_DTO bsegDto = billSegmentDate.getDTO();

		ServiceAgreement saDate = new ServiceAgreement_Id(bsegDto.getServiceAgreementId().getIdValue()).getEntity();
		ServiceAgreement_DTO saDto = saDate.getDTO();

		boolean protCrNoteSw = true;
		boolean protCorrNoteSw = true;
		boolean allowEstSw = false;
		boolean closingBsegFlg = false;

		String billStatFlg = "P";

		// 標準の請求セグメント画面:デバッグモードでDebug controlのClient Dataをチェックすると表示される項目
		String bsegInfo = "";
		String acctInfo = "";
		String billInfo = "";
		String saInfo = "";
		String acctId = billDto.getAccountId().getIdValue();
		String canBsegId = "";
		if (null != billSegmentDate.getCancelBillSegmentId()) {
			canBsegId = billSegmentDate.getCancelBillSegmentId().getIdValue();
		}
		// 最終請求の再計算か判定
		if (saDto.getEndDate() != null) {
			closingBsegFlg = bsegDto.getIsClosingBillSegment().value();
		}
		String creDttm = CmDateFormat.toString(billSegmentDate.getCreationDateTime());
		// ILM_DT
		String ilmDt = "";// "2015-05-26";
		// 会計日
		String accountingDt = CmDateFormat.toString(pageHeader.get(STRUCTURE.HEADER.ACCOUNTING_DT));
		// 請求日2
		String obcBillDt = "";// "2015-05-26";
		// PROCESS_DT 処理日
		String processDt = "";// "2015-05-26";
		// CURRENT_AMT
		String currentAmt = "";// "230.00";
		// 支払額
		String payoffAmt = "";// "230.00";
		// 請求セグメント終了日 算定期間終了日
		String cutoffDt = CmDateFormat.toString(pageHeader.get(STRUCTURE.HEADER.END_DT));
		// 期間開始日
		String startDt = CmDateFormat.toString(bsegDto.getStartDate());
		// 期間終了日
		String endDt = CmDateFormat.toString(bsegDto.getEndDate());

		StringBuffer xmlTemplate = new StringBuffer();

		xmlTemplate.append("<field name=\"BSEG_INFO\">").append(bsegInfo).append("</field>");
		xmlTemplate.append("<field name=\"ACCT_INFO\">").append(acctInfo).append("</field>");
		xmlTemplate.append("<field name=\"BILL_INFO\">").append(billInfo).append("</field>");
		xmlTemplate.append("<field name=\"SA_INFO\">").append(saInfo).append("</field>");
		// CURRENT_AMT
		xmlTemplate.append("<field name=\"CURRENT_AMT\">").append(currentAmt).append("</field>");
		// 支払額
		xmlTemplate.append("<field name=\"PAYOFF_AMT\">").append(payoffAmt).append("</field>");
		// アカウントID C1-BillLite
		xmlTemplate.append("<field name=\"ACCT_ID\">").append(acctId).append("</field>");
		xmlTemplate.append("<field name=\"SA_REL_ID\"></field>");
		xmlTemplate.append("<field name=\"PREM_INFO\"></field>");
		xmlTemplate.append("<field name=\"BSEG_PERIOD\"></field>");
		// 請求セグメント・ステータス名称
		xmlTemplate.append("<field name=\"BSEG_STAT_DESC\">").append(bsegStatDesc).append("</field>");
		xmlTemplate.append("<field name=\"BSEG_BCYC_INFO\"></field>");
		xmlTemplate.append("<field name=\"CAN_RSN_DESC\"></field>");
		xmlTemplate.append("<field name=\"MESSAGE_CAT_NBR\">0</field>");
		xmlTemplate.append("<field name=\"MESSAGE_NBR\"></field>");// 0
		xmlTemplate.append("<field name=\"EXP_MSG\"></field>");
		xmlTemplate.append("<field name=\"QTE_DTL_INFO\"></field>");
		xmlTemplate.append("<field name=\"QUOTE_ID\"></field>");
		xmlTemplate.append("<field name=\"USAGE_PERIOD\"></field>");
		xmlTemplate.append("<field name=\"ACTION_CANCEL_SW\">false</field>");
		xmlTemplate.append("<field name=\"ACTION_DELETE_SW\">false</field>");
		// 確定
		xmlTemplate.append("<field name=\"ACTION_FREEZE_SW\">").append(actionFreezeSw).append("</field>");
		xmlTemplate.append("<field name=\"ACTION_GENERATE_SW\">false</field>");
		xmlTemplate.append("<field name=\"ACTION_INIT_SW\">false</field>");
		// ACTION_REBILL_SW
		xmlTemplate.append("<field name=\"ACTION_REBILL_SW\">").append(actionRebillSw).append("</field>");
		xmlTemplate.append("<field name=\"ACTION_REGEN_SW\">false</field>");
		xmlTemplate.append("<field name=\"ACTION_UNDO_SW\">false</field>");
		xmlTemplate.append("<field name=\"ACTION_CR_NOTE_SW\">false</field>");
		xmlTemplate.append("<field name=\"ACTION_CORR_NOTE_SW\">false</field>");
		xmlTemplate.append("<field name=\"HIDE_FREEZE_SW\">false</field>");
		xmlTemplate.append("<field name=\"PROT_CANCEL_SW\">true</field>");
		xmlTemplate.append("<field name=\"PROT_DELETE_SW\">true</field>");
		// Disable Freeze
		xmlTemplate.append("<field name=\"PROT_FREEZE_SW\">").append(protFreezeSw).append("</field>");
		// Disable Generate
		xmlTemplate.append("<field name=\"PROT_GENERATE_SW\">").append(protGneerateSw).append("</field>");
		// Protect Initial Cancel Switch
		xmlTemplate.append("<field name=\"PROT_INIT_SW\">").append(protInitSw).append("</field>");
		// Protect Rebill Switch
		xmlTemplate.append("<field name=\"PROT_REBILL_SW\">").append(protRebillSw).append("</field>");
		xmlTemplate.append("<field name=\"PROT_UNDO_SW\">true</field>");
		// Disable Credit Note
		xmlTemplate.append("<field name=\"PROT_CR_NOTE_SW\">").append(protCrNoteSw).append("</field>");
		// Protect Correction Note
		xmlTemplate.append("<field name=\"PROT_CORR_NOTE_SW\">").append(protCorrNoteSw).append("</field>");
		xmlTemplate.append("<field name=\"CALC_DTLS_VISIBLE_SW\">N</field>");
		xmlTemplate.append("<field name=\"CALC_DTLS_ALLOWED_SW\">N</field>");
		xmlTemplate.append("<field name=\"USAGE_DTTM_ALLOWED_SW\">N</field>");
		xmlTemplate.append("<field name=\"USAGE_DTLS_VISIBLE_SW\">N</field>");
		// 請求セグメント終了日
		xmlTemplate.append("<field name=\"CUTOFF_DT\">").append(cutoffDt).append("</field>");
		// 会計日
		xmlTemplate.append("<field name=\"ACCOUNTING_DT\">").append(accountingDt).append("</field>");
		// 取消事由
		xmlTemplate.append("<field name=\"CAN_RSN_CD\">").append(canRsnCd).append("</field>");
		xmlTemplate.append("<field name=\"ALLOW_EST_SW\">").append(allowEstSw).append("</field>");
		xmlTemplate.append("<field name=\"BILLING_OPT_SW\">true</field>");
		xmlTemplate.append("<field name=\"USE_OLD_INFO_SW\">false</field>");
		// 請求日 C1-BillLite (請求日2)
		xmlTemplate.append("<field name=\"OBC_BILL_DT\">").append(obcBillDt).append("</field>");
		xmlTemplate.append("<field name=\"CREDIT_NOTE\"></field>");
		xmlTemplate.append("<field name=\"CORRECTION_NOTE\"></field>");
		// 請求ステータス C1-BillLite
		xmlTemplate.append("<field name=\"BILL_STAT_FLG\">").append(billStatFlg).append("</field>");
		xmlTemplate.append("<field name=\"SHOW_ACCTNG_DT_SW\">false</field>");
		xmlTemplate.append("<field name=\"FRZ_CNC_POP_UP_MSG\"></field>");
		// PROCESS_DT
		xmlTemplate.append("<field name=\"PROCESS_DT\">").append(processDt).append("</field>");
		xmlTemplate.append("<field name=\"SPECIAL_USAGE_FLG\"></field>");
		xmlTemplate.append("<field name=\"SATY_REQ_BD_SW\">false</field>");
		xmlTemplate.append("<field name=\"FUND_ACTG_FLG\">NTPR</field>");
		xmlTemplate.append("<field name=\"CURRENCY_CD\">JPY</field>");
		xmlTemplate.append("<field name=\"DEFAULT_FOR_FLG\"></field>");
		xmlTemplate.append("<field name=\"CHG_BSEG_STAT_FLG\"></field>");
		xmlTemplate.append("<field name=\"CHG_SQ_OVERRIDE_SW\">false</field>");
		xmlTemplate.append("<field name=\"CHG_ITEM_OVERRIDE_SW\">false</field>");
		xmlTemplate.append("<field name=\"BSEG_ID\">").append(bsegId).append("</field>");
		// 請求サイクル C1-BillLite
		xmlTemplate.append("<field name=\"BILL_CYC_CD\"></field>");
		// ウィンドウ開始日 C1-BillLite
		xmlTemplate.append("<field name=\"WIN_START_DT\"></field>");
		xmlTemplate.append("<field name=\"CAN_RSN_CD2\"></field>");
		xmlTemplate.append("<field name=\"CAN_BSEG_ID\">").append(canBsegId).append("</field>");
		xmlTemplate.append("<field name=\"SA_ID\">").append(saId).append("</field>");
		xmlTemplate.append("<field name=\"BILL_ID\">").append(billId).append("</field>");
		// 開始日
		xmlTemplate.append("<field name=\"START_DT\">").append(startDt).append("</field>");
		xmlTemplate.append("<field name=\"END_DT\">").append(endDt).append("</field>");
		xmlTemplate.append("<field name=\"EST_SW\">false</field>");
		// 最終請求FLG
		xmlTemplate.append("<field name=\"CLOSING_BSEG_SW\">").append(closingBsegFlg).append("</field>");
		xmlTemplate.append("<field name=\"SQ_OVERRIDE_SW\">false</field>");
		xmlTemplate.append("<field name=\"ITEM_OVERRIDE_SW\">false</field>");
		xmlTemplate.append("<field name=\"PREM_ID\"></field>");
		// BSEG_STAT_FLG
		xmlTemplate.append("<field name=\"BSEG_STAT_FLG\">").append(bsegStatFlg).append("</field>");
		xmlTemplate.append("<field name=\"CRE_DTTM\">").append(creDttm).append("</field>");
		// ステータス変更日時
		xmlTemplate.append("<field name=\"STAT_CHG_DTTM\">").append(statChgDttm).append("</field>");
		xmlTemplate.append("<field name=\"REBILL_SEG_ID\"></field>");
		xmlTemplate.append("<field name=\"MASTER_BSEG_ID\"></field>");
		xmlTemplate.append("<field name=\"QUOTE_DTL_ID\"></field>");
		xmlTemplate.append("<field name=\"BSEG_DATA_AREA\"></field>");
		xmlTemplate.append("<field name=\"MDM_START_DTTM\"></field>");
		xmlTemplate.append("<field name=\"MDM_END_DTTM\"></field>");
		xmlTemplate.append("<field name=\"BILL_SCNR_ID\"></field>");
		// ILM_DT
		xmlTemplate.append("<field name=\"ILM_DT\">").append(ilmDt).append("</field>");
		xmlTemplate.append("<field name=\"ILM_ARCH_SW\">false</field>");
		// 画面参照時、セグメントバージョン
		xmlTemplate.append("<field name=\"VERSION\">").append(bsegVersion).append("</field>");
		xmlTemplate.append("<field name=\"C1_T_CHG_BSEG_STAT_FLG\"></field>");
		xmlTemplate.append("<field name=\"C1_T_CHG_SQ_OVERRIDE_SW\">false</field>");
		xmlTemplate.append("<field name=\"C1_T_CHG_ITEM_OVERRIDE_SW\">false</field>");

		return xmlTemplate;
	}

	/**
	 * Bill_Idを文字列に出力
	 * @param inDate DocumentTypeLookup 変換前データ
	 * @return 変換後データ
	 */
	public static final String toString(Bill_Id inDate) {
		if (inDate == null) {
			return "";
		} else {
			return inDate.toString();
		}
	}

	/**
	 * User_Idを文字列に出力
	 * @param inDate DocumentTypeLookup 変換前データ
	 * @return 変換後データ
	 */
	public static final String toString(User_Id inDate) {
		if (inDate == null) {
			return "";
		} else {
			return inDate.toString();
		}
	}

	/**
	 *Integerを文字列に出力
	 * @param inDate DocumentTypeLookup 変換前データ
	 * @return 変換後データ
	 */
	public static final String toString(Integer inDate) {
		if (inDate == null) {
			return "";
		} else {
			return inDate.toString();
		}
	}

	/**
	 * DocumentTypeLookupを文字列に出力
	 * @param inDate DocumentTypeLookup 変換前データ
	 * @return 変換後データ
	 */
	public static final String toString(DocumentTypeLookup inDate) {
		if (inDate == null) {
			return "";
		} else {
			return inDate.toString();
		}
	}

	/**
	 * BigIntegerを文字列に出力
	 * @param inDate Date 変換前データ
	 * @return 変換後データ
	 */
	public static final String toString(BigInteger inDate) {
		if (inDate == null) {
			return "";
		} else {
			return inDate.toString();
		}
	}
}
