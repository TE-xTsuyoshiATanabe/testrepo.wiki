Welcome to the testrepo wiki!

# 運用ルール
## 基本
- PRには、事前のコンパイル＆リンク確認を必須とする　(暗号化は必須としない)
- マージは、基本的にレビューメンバー全員のLGTMの取得が望ましいが、レビューメンバーの作業状況にも左右されるため、要相談
- 強制オプション　-f の**rebase以外**での原則使用禁止 (ブランチを破壊する可能性があるため)
- Mergeの実行は、PRオーナーが行う
- Merge実施後、PRブランチは削除する (PRブランチを削除してもレビュー履歴は、残ります)
- レビュー指摘の修正をそのままMergeするか、新規でCommitし直すかは、その都度相談とする　
（たわいのない指摘(Indexの違いやコメントメッセージの修正など))そのままMergeした場合、コミット履歴が汚くなる）

## レビューの流れ
    1. PRのソースコードをチェック

**疑問点や指摘事項有り**

    2. 疑問点や指摘事項をコメントとして記入
    3. PRへラベル "±0 NC Xxxx"(Xxxxは自分の名前)を付ける
    4. 登録者は、回答を記入し、必要であればソースコードを修正しpushする
    5. 1へ戻る

**LGTMの場合**

    2. LGTMをコメントへ記入
    3. PRへラベル "+1 LGTM Xxxx"(Xxxxは自分の名前)を付ける

用語

    LGTM ... Looks good to me : コードレビューがokのときに記載するのがトレンドらしい
    WIP  ... Work In Progress : 何か作業中（レビュー前）な状態
    PR   ... Pull Reques

# コーディングルール
## 「C++test」ツールによるチェック項目一覧
* 初期化の前に使用しない (BD-PB-NOTINIT-1) 
* すべての変数を初期化する (INIT-03-3) 
* if、else if、else 文の本体を構成する文は、常に括弧中に内包されなければならない (JSF-059_b-2) 
* Cyclomatic 複雑度の限度 20 に従う (METRICS-28-3) 
* ソース ファイルが 1000 行を超えないようにする (METRICS-24_duplicated_1-5) 
* すべてのif...else if 構文は、else 節で終了しなければならない (MISRA2004-14_10-3) 
* goto 文を用いてはならない (MISRA2004-14_4-3) 
* switch の最後の節は、default 節でなければならない (MISRA2004-15_3-3) 
* const の char へのポインターでない限り、オブジェクトに文字列リテラルを代入してはならない (MISRA2012-RULE-7_4-3)

## 推奨ルール
* タブは使用しない事
* インデントレベルは、4スペースとする事
* ')' と '{' の間に、スペースを一つ入れる事
* if, while, switch, for と '(' の間にスペースを一つ入れる事
* if, else, while, switch, for, else と そのブロック開始の '{' は、同一行に記入する事
* else if は、同一行に記入する事
* '(' の後ろと ')'の前に、スペースを入れない事
* 演算子(+, -, ||, &&, 等々)の前後にスペースを一つ入れる事
* 行の終わりに入ってしまったスペースやタブは、削除する事

# コーディングルール詳細
## すべての変数を初期化する (INIT-03-3)
### チェックにより発生する警告文

    * 変数 xxx は宣言時に初期化されていない

### 解説

    整数型(char/short/int/long/unsigned char/unsigned short/unsigned int/unsigned long)および
    実数型(float/double/long double)で宣言された変数は、宣言時に初期化しなければならない。

### 修正例
修正前

    001 void ControllerOpenApp_ShowImageData(unsigned short object_id)
    002 {
    003     unsigned short imgObj_ofs;
    004     unsigned short width, height;
    005     unsigned char *pDat;
    006     int i,j;

警告文

    003: 変数 imgObj_ofs は宣言時に初期化されていない
    004: 変数 height は宣言時に初期化されていない
    004: 変数 width は宣言時に初期化されていない
    006: 変数 i は宣言時に初期化されていない
    006: 変数 j は宣言時に初期化されていない

修正方法

    * 整数型および実数型のデータ宣言で初期値を設定する。

修正後

    001 void ControllerOpenApp_ShowImageData(unsigned short object_id)
    002 {
    003     unsigned short imgObj_ofs = 0;
    004     unsigned short width = 0, height = 0;
    005     unsigned char *pDat;
    006     int i = 0, j = 0;

## if、else if、else 文の本体を構成する文は、常に括弧中に内包されなければならない (JSF-059_b-2)
### チェックにより発生する警告文

    * 関数 xxxx の if 文の後にブロックがなければならない
    * 関数 xxxx の else 文の後にブロックがなければならない

### 解説
if、else if、else の後ろには、括弧が必要である。

### 修正例
修正前

    001 static TMO cam_waitime(uint8_t onoff, uint32_t config)
    002 {
    003     if (onoff == 0)                                 // カメラOFF
    004         return(CAM_FLGWAIT_OFF);
    005     else if (!(config & 0x00000001))                // Still 7.5 fsp固定
    006         return(CAM_FLGWAIT_STILL);
    007     else if ((config & 0x00003000) == 0x00000000)   // Movie 15 fps
    008         return(CAM_FLGWAIT_150FPS);
    009     else if ((config & 0x00003000) == 0x00001000)   // Movie 10 fps
    010        return(CAM_FLGWAIT_100FPS);
    011     else if ((config & 0x00003000) == 0x00002000)   // Movie 7.5 fps
    012        return(CAM_FLGWAIT_075FPS);
    013     else if ((config & 0x00003000) == 0x00003000)   // Movie 5 fps
    014        return(CAM_FLGWAIT_050FPS);
    015     else                                            // Else
    016        return(CAM_FLGWAIT_OFF);

警告文

    * 003: 関数 cam_waitime の if 文の後にブロックがなければならない
    * 005: 関数 cam_waitime の if 文の後にブロックがなければならない
    * 007: 関数 cam_waitime の if 文の後にブロックがなければならない
    * 009: 関数 cam_waitime の if 文の後にブロックがなければならない
    * 011: 関数 cam_waitime の if 文の後にブロックがなければならない
    * 013: 関数 cam_waitime の if 文の後にブロックがなければならない
    * 015: 関数 cam_waitime の else 文の後にブロックがなければならない

修正方法

    * if、else if、else 文の本体を括弧で囲む

修正後

    001 static TMO cam_waitime(uint8_t onoff, uint32_t config)
    002 {
    003     if (onoff == 0) {                                 // カメラOFF
    004         return(CAM_FLGWAIT_OFF);
    005     } else if (!(config & 0x00000001)) {              // Still 7.5 fsp固定
    006         return(CAM_FLGWAIT_STILL);
    007     } else if ((config & 0x00003000) == 0x00000000) { // Movie 15 fps
    008         return(CAM_FLGWAIT_150FPS);
    009     } else if ((config & 0x00003000) == 0x00001000) { // Movie 10 fps
    010         return(CAM_FLGWAIT_100FPS);
    011     } else if ((config & 0x00003000) == 0x00002000) { // Movie 7.5 fps
    012         return(CAM_FLGWAIT_075FPS);
    013     } else if ((config & 0x00003000) == 0x00003000) { // Movie 5 fps
    014         return(CAM_FLGWAIT_050FPS);
    015     } else {                                          // Else
    016         return(CAM_FLGWAIT_OFF);
    017     }


## すべてのif...else if 構文は、else 節で終了しなければならない (MISRA2004-14_10-3)
### チェックにより発生する警告文

    * 最後の if...else 構造の後に else を置く

### 解説

    すべてのif...else if 構文の最後は、else 節で終了しなければならない。
    ただし、if 構文単体の場合は、else 節で終了する必要はない。

### 修正例
修正前

    001    if (IsUsbPowOn() == false) {  //USB起動時は除外
    002        if (trigger == TRIGGER_NFC) {
    003            m_connectStartAfterTmInitFlg = true;
    004            m_tmMode = TM_NFC;
    005            ControllerGlobalConnection_InitConnectionPrms();
    006        } else if (trigger == TRIGGER_POWER_SWITCH) {
    007            BT_ADDR btAddr;
    008            STG_GetPairedBtAddr(&btAddr);
    009            if (btAddr.lap==0 && btAddr.uap==0 && btAddr.nap==0) {
    010                m_tmMode = TM_INIT;  //pairing. Limboでの表示を経由してから開始。
    011            } else {
    012                m_connectStartAfterTmInitFlg = true;
    013                m_tmMode = TM_CONNECT;
    014                ControllerGlobalConnection_InitConnectionPrms();
    015            }
    016        }
    017    }
    018    MON_Trace(MID_CTRL,LV_INFO, true, " TM_INITIALIZE_EVENT  boot_tm trigger:%d tmMode:%d\r\n", trigger, m_tmMode)

警告文

    * 006: 最後の if...else 構造の後に else を置く

修正方法

    * 指摘箇所のif...else 構造へ else を追加する。

修正後

    001    if (IsUsbPowOn() == false) {  //USB起動時は除外
    002        if (trigger == TRIGGER_NFC) {
    003            m_connectStartAfterTmInitFlg = true;
    004            m_tmMode = TM_NFC;
    005            ControllerGlobalConnection_InitConnectionPrms();
    006        } else if (trigger == TRIGGER_POWER_SWITCH) {
    007            BT_ADDR btAddr;
    008            STG_GetPairedBtAddr(&btAddr);
    009            if (btAddr.lap==0 && btAddr.uap==0 && btAddr.nap==0) {
    010                m_tmMode = TM_INIT;  //pairing. Limboでの表示を経由してから開始。
    011            } else {
    012                m_connectStartAfterTmInitFlg = true;
    013                m_tmMode = TM_CONNECT;
    014                ControllerGlobalConnection_InitConnectionPrms();
    015            }
    016        } else {
    017            // Do noting.
    018        }
    019    }
    020    MON_Trace(MID_CTRL,LV_INFO, true, " TM_INITIALIZE_EVENT  boot_tm trigger:%d tmMode:%d\r\n", trigger, m_tmMode);

### 注意点
単純に else 節を追加した場合、else 節が Dead code となる場合がある。

**Dead Codeとなる例**

修正前

    003 void func(int data)
    004 {
    005     if (data != 1 && data != 2) {
    006         return;
    007     }
            ....

    015     if (data == 1) {
                ....
    020     } else if (data == 2) {
                ....
    028     }

警告文

    * 020: 最後の if...else 構造の後に else を置く

修正後

    003 void func(int data)
    004 {
    005     if (data != 1 && data != 2) {
    006         return;
    007     }
            ....
    015     if (data == 1) {
                ....
    020     } else if (data == 2) {
                ....
    028     } else { // 最後の if...else 構造の後に else を置く対応で else 節を追加
               ....
    031     }

line 005 でdataは 1または2に限定されるため、追加した line 028の else 節は、 Dead codeとなる。

Dead code にならない修正例

    003 void func(int data)
    004 {
    005     if (data != 1 && data != 2) {
    006         return;
    007     }
            ....
    015     if (data == 1) {
                ....
    020     } else { // data == 2の場合
                ....
    028     }

line 020 の else if 節を else 節へ変更すれば、Dead code とならない。

## switch の最後の節は、default 節でなければならない (MISRA2004-15_3-3)
### チェックにより発生する警告文

    * default が最後の節ではない
    * switch 文に default 節がない

### 解説
switch には、必ずdefault 節を設け、且つ最後の節とする。

### 修正例1
修正前

    015
    016 switch (req->bmRequest & USB_REQ_TYPE_MASK) {
    017   /* CDC Class Requests -------------------------------*/
    018   case USB_REQ_TYPE_CLASS :
            ....
    028     break;
    029   default:
    030       USBD_CtlError (pdev, req);
    031       return USBD_FAIL;
    032   case USB_REQ_TYPE_STANDARD:
            ....
    044 }
    045

警告文

    * 016: default が最後の節ではない

修正方法

    * default 節を最後の節に移動する。

修正後

    015
    016 switch (req->bmRequest & USB_REQ_TYPE_MASK) {
    017   /* CDC Class Requests -------------------------------*/
    018   case USB_REQ_TYPE_CLASS :
            ....
    028     break;
    029   case USB_REQ_TYPE_STANDARD:
           ....
    041   default:
    042       USBD_CtlError (pdev, req);
    043       return USBD_FAIL;
    044 }
    045

### 修正例2
修正前

    024 switch (dst_adrs->type) {
    025   case L2_IP :
    026     if (ipv4_send(nbd, (IP_OBJ*)udp_obj,
    027                   t_src_adrs,
    028                   dst_adrs,
    029                   L3_UDP,
    030                   K_FALSE ) == K_ERROR) {
    031         KS_DEBUG_LOG( KS_DEBUG_UDP_ERR, ("udp_send: ipv4_send error\n",1,2,3,4,5,6) );
    032         goto errExit;
    033     }
    034     break;
    035   case L2_IPV6 :
    036     if (ipv6_send(nbd,
    037                   (IPV6_OBJ*)udp_obj,
    038                   t_src_adrs,
    039                   dst_adrs,
    040                   L3_UDP,
    041                   K_FALSE) == K_ERROR) {
    042     KS_DEBUG_LOG( KS_DEBUG_UDP_ERR, ("udp_send: ipv6_send error\n",1,2,3,4,5,6) );
    043     goto errExit;
    044     }
    045     break;
    046 }
    047

警告文

    * 024: switch 文に default 節がない

修正方法

    * default 節を最後の節に追加する。

修正後

    024 switch (dst_adrs->type) {
    025   case L2_IP :
    026     if (ipv4_send(nbd, (IP_OBJ*)udp_obj,
    027                   t_src_adrs,
    028                   dst_adrs,
    029                   L3_UDP,
    030                   K_FALSE ) == K_ERROR) {
    031         KS_DEBUG_LOG( KS_DEBUG_UDP_ERR, ("udp_send: ipv4_send error\n",1,2,3,4,5,6) );
    032         goto errExit;
    033     }
    034     break;
    035   case L2_IPV6 :
    036     if (ipv6_send(nbd,
    037                   (IPV6_OBJ*)udp_obj,
    038                   t_src_adrs,
    039                   dst_adrs,
    040                   L3_UDP,
    041                   K_FALSE) == K_ERROR) {
    042     KS_DEBUG_LOG( KS_DEBUG_UDP_ERR, ("udp_send: ipv6_send error\n",1,2,3,4,5,6) );
    043     goto errExit;
    044     }
    045     break;
    046   default:
    047     // Do noting.
    048     break;
    049 }
    050

### 注意点
単純に switch へ default を追加した場合、default が Dead code となる場合がある。

**Dead Codeとなる例**

修正前

    016 switch (pt) {
    017   case A:
    018   case B:
          ....
    025   switch (pt) {
    026       case A:
                ....
    029         break;
    030       case B:
                ....
    041         break;
    042     }
    043     break;
    044   case D:
            ....
    047     break;
    048   default:
    049     break;
    050 }

警告文

    * 025: switch 文に default 節がない

修正後

    016 switch (pt) {
    017   case A:
    018   case B:
          ....
    025   switch (pt) {
    026       case A:
                ....
    029         break;
    030       case B:
                ....
    041         break;
    042       default:
    043         // Do noting
    044         break;
    045     }
    046     break;
    047   case D:
            ....
    050     break;
    051   default:
    052     break;
    053 }

line 017, 018 で pt は AまたはBに限定されるため、追加した line 042の default: は、 Dead codeとなる。

Dead code にならない修正例

    016 switch (pt) {
    017   case A:
    018   case B:
          ....
    025   switch (pt) {
    026       case A:
                ....
    029         break;
    030       default: // case B:
                ....
    041         break;
    042     }
    043     break;
    044   case D:
            ....
    047     break;
    048   default:
    049     break;
    050 }

line 030 の case B: を default: へ変更すれば、Dead code とならない。


## const の char へのポインターでない限り、オブジェクトに文字列リテラルを代入してはならない (MISRA2012-RULE-7_4-3)
### チェックにより発生する警告文

    * 文字列リテラル xxx を非 const オブジェクトへのポインターにキャストしている
    * 文字列リテラル xxx を非 const オブジェクトへのポインターに代入している
    * 文字列リテラル xxx を関数 yyy に非 const オブジェクトへのポインターとして渡している

### 解説
    文字列リテラルは、基本的に書換え不可であり、書き換えた場合の動作は保障されていない。
    故に、文字列リテラルは全て const オブジェクトへのポインターとして扱うことを保証しなければならない。

    しかし、事の本質は、他の配列と異なり、文字列リテラルという特殊な配列を含んでしまう、文字列のポインタの扱い方にある。 
    文字列のポインタは、基本的に const オブジェクトへのポインターであるべきであり、書き換えが必要な場合にのみ
    非 const オブジェクトへのポインターとすべきである。

### 修正例1
修正前

    052 
    053 void bl_protect(int argc, int argd[])
    054 {
    055     fota_status_t tmpstat;
    056     char          *strstr;
            ....
    066     strstr = "Defined";
    067 

警告文

    * 066: 文字列リテラル Defined を非 const オブジェクトへのポインターに代入している

修正方法

    * 代入するデータのデータ型を char * 型から const char * 型に変更する。

修正後

    052 
    053 void bl_protect(int argc, int argd[])
    054 {
    055     fota_status_t tmpstat;
    056     const char    *strstr;
            ....
    066     strstr = "Defined";
    067 

### 修正例2
修正前

    064 static uint8_t* get_USBD_PRODUCT_HS_STRING(void){
    065     switch (g_USB_mode) {
    066       case 0:
    067         return (uint8_t*)"STM32 Virtual ComPort in HS mode";
    068       case 1:
    069         return (uint8_t*)"DFU in HS mode";
    070       default:
    071         return (uint8_t*)"Joystick in HS mode";
    072     }
    073 }

警告文

    * 067: 文字列リテラル STM32 Virtual ComPort in HS mode を非 const オブジェクトへのポインターにキャストしている 
    * 069: 文字列リテラル DFU in HS mode を非 const オブジェクトへのポインターにキャストしている 
    * 071: 文字列リテラル Joystick in HS mode を非 const オブジェクトへのポインターにキャストしている 

修正方法

    * 関数のリターン型をconst オブジェクトへのポインターに変更し、キャストもそのオブジェクトへのポインター型に変更する。

修正後

    064 static const uint8_t* get_USBD_PRODUCT_HS_STRING(void){
    065     switch (g_USB_mode) {
    066       case 0:
    067         return (const uint8_t*)"STM32 Virtual ComPort in HS mode";
    068       case 1:
    069         return (const uint8_t*)"DFU in HS mode";
    070       default:
    071         return (const uint8_t*)"Joystick in HS mode";
    072     }
    073 }

### 修正例3
修正前

    353 void assert_failed(char* file, unsigned long line, unsigned int val)
    354 {
            /* fileの内容は参照のみで変更していない */
            ....
    377 }
        .....

    400 {
            ....
    448  assert_failed(__FILE__, __LINE__, val);
    449 }

警告文

    * 448: 文字列リテラル C:\xxx\btw.c を関数 assert_failed に非 const オブジェクトへのポインターとして渡している

修正方法

    * assert_failed() の引数　char* file を　const オブジェクトへのポインター型に変更する

修正後

    353 void assert_failed(const char* file, unsigned long line, unsigned int val)
    354 {
            /* fileの内容は参照のみで変更していない */
            ....
    377 }
        .....

    400 {
            ....
    448     assert_failed(__FILE__, __LINE__, val);
    449 }

### 修正例4
修正前

    353 void str_change(char* file)
    354 {
            /* fileの内容を変更する場合がある */
            ....
    377 }
        .....

    400 {
            ....
    448     str_change("ABCDEFG");
    449 }

警告文

    * 448: 文字列リテラル ABCDEFG を関数 str_change に非 const オブジェクトへのポインターとして渡している

修正方法

   * 文字列リテラルを直接渡さずに、書き換え可能なメモリにコピーして渡す。

修正後

    353 void str_change(char* file)
    354 {
            /* fileの内容を変更する場合がある */
            ....
    377 }
        .....

    400 {
    401     char file[] = "ABCDEFG";
            ....
    449     str_change(file);
    450 }

