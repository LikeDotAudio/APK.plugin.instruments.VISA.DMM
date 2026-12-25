# Command tables

A script made this list from the `.komand` files: 214 entries.
Do not edit by hand.


## `34401A/34401A.komand` — 34401A


### set (98)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Set_Ese` | `*ESE <value>` | integer | yes |
| `Set_Psc_0` | `*PSC 0` |  | yes |
| `Set_Psc_1` | `*PSC 1` |  | yes |
| `Set_Psc` | `*PSC <value>` | bool | yes |
| `Set_Sre` | `*SRE <value>` | integer | yes |
| `Set_dB_Ref` | `:CALCulate:DB:REFerence <value>` | numeric |  |
| `Set_dBm_Ref_1000` | `:CALCulate:DBM:REFerence 1000` |  | yes |
| `Set_dBm_Ref_110` | `:CALCulate:DBM:REFerence 110` |  | yes |
| `Set_dBm_Ref_1200` | `:CALCulate:DBM:REFerence 1200` |  | yes |
| `Set_dBm_Ref_124` | `:CALCulate:DBM:REFerence 124` |  | yes |
| `Set_dBm_Ref_125` | `:CALCulate:DBM:REFerence 125` |  | yes |
| `Set_dBm_Ref_135` | `:CALCulate:DBM:REFerence 135` |  | yes |
| `Set_dBm_Ref_150` | `:CALCulate:DBM:REFerence 150` |  | yes |
| `Set_dBm_Ref_250` | `:CALCulate:DBM:REFerence 250` |  | yes |
| `Set_dBm_Ref_300` | `:CALCulate:DBM:REFerence 300` |  | yes |
| `Set_dBm_Ref_50` | `:CALCulate:DBM:REFerence 50` |  | yes |
| `Set_dBm_Ref_500` | `:CALCulate:DBM:REFerence 500` |  | yes |
| `Set_dBm_Ref_600` | `:CALCulate:DBM:REFerence 600` |  | yes |
| `Set_dBm_Ref_75` | `:CALCulate:DBM:REFerence 75` |  | yes |
| `Set_dBm_Ref_800` | `:CALCulate:DBM:REFerence 800` |  | yes |
| `Set_dBm_Ref_8000` | `:CALCulate:DBM:REFerence 8000` |  | yes |
| `Set_dBm_Ref_900` | `:CALCulate:DBM:REFerence 900` |  | yes |
| `Set_dBm_Ref_93` | `:CALCulate:DBM:REFerence 93` |  | yes |
| `Set_dBm_Ref` | `:CALCulate:DBM:REFerence <value>` | enum |  |
| `Set_Math_Function` | `:CALCulate:FUNCtion <function>` | enum |  |
| `Set_Math_Function_AVER` | `:CALCulate:FUNCtion AVER` |  | yes |
| `Set_Math_Function_DB` | `:CALCulate:FUNCtion DB` |  | yes |
| `Set_Math_Function_DBM` | `:CALCulate:FUNCtion DBM` |  | yes |
| `Set_Math_Function_LIM` | `:CALCulate:FUNCtion LIM` |  | yes |
| `Set_Math_Function_NULL` | `:CALCulate:FUNCtion NULL` |  | yes |
| `Set_Limit_Lower` | `:CALCulate:LIMit:LOWer <value>` | unknown | yes |
| `Set_Limit_Upper` | `:CALCulate:LIMit:UPPer <value>` | unknown | yes |
| `Set_Null_Offset` | `:CALCulate:NULL:OFFSet <value>` | numeric |  |
| `Set_Null_Offset_Alt` | `:CALCulate:NULL:OFFSet <value>` | numeric | yes |
| `Enable_Math` | `:CALCulate:STATe <state>` | bool |  |
| `Enable_Math_OFF` | `:CALCulate:STATe OFF` |  | yes |
| `Enable_Math_ON` | `:CALCulate:STATe ON` |  | yes |
| `Set_Calibration_Secure_State` | `CALibration:SECure:STATe <value>` | bool | yes |
| `Set_Secure_State` | `:CALibration:SECure:STATe <value>` | bool | yes |
| `Set_Calibration_Secure_State_OFF` | `CALibration:SECure:STATe OFF` |  | yes |
| `Set_Secure_State_OFF` | `:CALibration:SECure:STATe OFF` |  | yes |
| `Set_Calibration_Secure_State_ON` | `CALibration:SECure:STATe ON` |  | yes |
| `Set_Secure_State_ON` | `:CALibration:SECure:STATe ON` |  | yes |
| `Set_Calibration_String` | `CALibration:STRing <value>` | unknown | yes |
| `Set_Calibration_Value` | `CALibration:VALue <value>` | numeric | yes |
| `Set_Data_Feed` | `DATA:FEED <value>` | unknown | yes |
| `Set_Db_Reference` | `:DB:REFerence <value>` | enum | yes |
| `Set_Detector_Bandwidth` | `DETector:BANDwidth <value>` | unknown | yes |
| `Display_Text` | `:DISPlay:TEXT <string>` | string |  |
| `Set_Frequency_Aperture` | `FREQuency:APERture <value>` | unknown | yes |
| `Set_Frequency_Voltage_Range` | `FREQuency:VOLTage:RANGe <value>` | numeric | yes |
| `Set_Fresistance_Nplcycles` | `FRESistance:NPLCycles <value>` | integer | yes |
| `Set_Fresistance_Range` | `FRESistance:RANGe <value>` | numeric | yes |
| `Set_Fresistance_Resolution` | `FRESistance:RESolution <value>` | unknown | yes |
| `Set_Func` | `FUNCtion "<value>"` | enum |  |
| `Set_Func_CONT` | `FUNCtion "CONT"` |  | yes |
| `Set_Func_CURR_AC` | `FUNCtion "CURR:AC"` |  | yes |
| `Set_Func_CURR_DC` | `FUNCtion "CURR:DC"` |  | yes |
| `Set_Func_DIOD` | `FUNCtion "DIOD"` |  | yes |
| `Set_Func_FREQ` | `FUNCtion "FREQ"` |  | yes |
| `Set_Func_FRES` | `FUNCtion "FRES"` |  | yes |
| `Set_Func_PER` | `FUNCtion "PER"` |  | yes |
| `Set_Func_RES` | `FUNCtion "RES"` |  | yes |
| `Set_Func_VOLT_AC` | `FUNCtion "VOLT:AC"` |  | yes |
| `Set_Func_VOLT_DC` | `FUNCtion "VOLT:DC"` |  | yes |
| `Set_Input_Impedance` | `:INPut:IMPedance:AUTO <state>` | bool |  |
| `Set_Input_Impedance_OFF` | `:INPut:IMPedance:AUTO OFF` |  | yes |
| `Set_Input_Impedance_ON` | `:INPut:IMPedance:AUTO ON` |  | yes |
| `Set_Period_Aperture` | `PERiod:APERture <value>` | numeric | yes |
| `Set_Period_Voltage_Range` | `PERiod:VOLTage:RANGe <value>` | numeric | yes |
| `Set_Rang` | `RANG <value>` |  | yes |
| `Set_Rang_Auto` | `RANG:AUTO <value>` |  | yes |
| `Set_Resolution_Nplcycles` | `RESistance:NPLCycles <value>` | integer | yes |
| `Set_Resolution_Range` | `RESistance:RANGe <value>` | numeric | yes |
| `Set_Resolution_Resolution` | `RESistance:RESolution <value>` | unknown | yes |
| `Set_Sample_Count` | `:SAMPle:COUNt <count>` | integer |  |
| `Set_Sens_Volt_Nplc` | `SENS:VOLT:NPLC <value>` |  | yes |
| `Set_AC_Bandwidth_20` | `:SENSe:DETector:BANDwidth 20` |  | yes |
| `Set_AC_Bandwidth_200` | `:SENSe:DETector:BANDwidth 200` |  | yes |
| `Set_AC_Bandwidth_3` | `:SENSe:DETector:BANDwidth 3` |  | yes |
| `Set_AC_Bandwidth` | `:SENSe:DETector:BANDwidth <filter>` | enum |  |
| `Set_Integration_NPLC` | `:SENSe:VOLTage:DC:NPLC <nplc>` | integer |  |
| `Set_DCV_Range` | `:SENSe:VOLTage:DC:RANGe <range>` | numeric |  |
| `Set_Autorange` | `:SENSe:VOLTage:DC:RANGe:AUTO <state>` | bool |  |
| `Set_Autorange_OFF` | `:SENSe:VOLTage:DC:RANGe:AUTO OFF` |  | yes |
| `Set_Autorange_ON` | `:SENSe:VOLTage:DC:RANGe:AUTO ON` |  | yes |
| `Set_Questionable_Enable` | `:STATus:QUEStionable:ENABle <value>` | integer | yes |
| `Set_State_Questionable_Enable` | `STATus:QUEStionable:ENABle <value>` | integer | yes |
| `Set_System_Beeper_State` | `SYSTem:BEEPer:STATe <value>` | bool | yes |
| `Set_System_Beeper_State_OFF` | `SYSTem:BEEPer:STATe OFF` |  | yes |
| `Set_System_Beeper_State_ON` | `SYSTem:BEEPer:STATe ON` |  | yes |
| `Set_Trigger_Count` | `:TRIGger:COUNt <count>` | integer |  |
| `Set_Trigger_Delay` | `:TRIGger:DELay <delay>` | numeric |  |
| `Set_Trigger_Source` | `:TRIGger:SOURce <source>` | enum |  |
| `Set_Trigger_Source_BUS` | `:TRIGger:SOURce BUS` |  | yes |
| `Set_Trigger_Source_EXT` | `:TRIGger:SOURce EXT` |  | yes |
| `Set_Trigger_Source_IMM` | `:TRIGger:SOURce IMM` |  | yes |
| `Set_Voltage_Range` | `VOLTage:RANGe <value>` | numeric | yes |

### do (36)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Clear_Status` | `*CLS` |  |  |
| `Do_Opc` | `*OPC` |  | yes |
| `Reset_Device` | `*RST` |  |  |
| `Do_Trg` | `*TRG` |  | yes |
| `Abort` | `:ABORt` |  |  |
| `Do_Back_Goto` | `BACK:GOTO` |  | yes |
| `Do_Calibration_Secure` | `CALibration:SECure` |  | yes |
| `Do_Calibration_Secure_Code` | `CALibration:SECure:CODE` |  | yes |
| `Do_Secure_Code` | `:CALibration:SECure:CODE` |  | yes |
| `Do_Configure_Frequency` | `CONF:FREQ` |  | yes |
| `Do_Configure_Voltage` | `CONF:VOLT` |  | yes |
| `Select_Continuity` | `:CONFigure:CONTinuity` |  |  |
| `Select_AC_Current` | `:CONFigure:CURRent:AC` |  |  |
| `Select_DC_Current` | `:CONFigure:CURRent:DC` |  |  |
| `Select_Diode` | `:CONFigure:DIODe` |  |  |
| `Select_Resistance_4W` | `:CONFigure:FRESistance` |  |  |
| `Do_Configure_Period` | `CONFigure:PERiod` |  | yes |
| `Select_Resistance_2W` | `:CONFigure:RESistance` |  |  |
| `Select_AC_Volts` | `:CONFigure:VOLTage:AC` |  |  |
| `Select_DC_Volts` | `:CONFigure:VOLTage:DC` |  |  |
| `Do_Data_Points?_All` | `DATA:POINts? ALL` |  | yes |
| `Do_Dcv_Dcv` | `DCV:DCV` |  | yes |
| `Clear_Display` | `:DISPlay:TEXT:CLEar` |  |  |
| `Do_Text_Clear` | `:DISPlay:TEXT:CLEar` |  | yes |
| `Do_Frequency_Voltage` | `FREQuency:VOLTage` |  | yes |
| `Initiate` | `:INITiate` |  |  |
| `Do_Period_Voltage` | `PERiod:VOLTage` |  | yes |
| `Do_Sense_Function` | `SENSe:FUNCtion` |  | yes |
| `Auto_Zero_OFF` | `:SENSe:ZERO:AUTO OFF` |  |  |
| `Auto_Zero_ON` | `:SENSe:ZERO:AUTO ON` |  |  |
| `Do_State_Preset` | `STATus:PRESet` |  | yes |
| `Do_System_Beeper` | `SYSTem:BEEPer` |  | yes |
| `Do_System_Local` | `SYSTem:LOCal` |  | yes |
| `Do_System_Remote` | `SYSTem:REMote` |  | yes |
| `Do_System_Rwlock` | `SYSTem:RWLock` |  | yes |
| `Do_Trigger_Source_Immediate` | `TRIGger:SOURce:IMMediate` |  | yes |

### rig (5)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Setup_Limits` | `:CALCulate:LIMit:LOWer <lower>;:CALCulate:LIMit:UPPer <upper>` | numeric | yes |
| `Config_Resistance_4Wire` | `:CONFigure:FRESistance <range>,<resolution>` | numeric |  |
| `Config_Temperature` | `:CONFigure:TEMPerature <probe_type>,<sensor_type>` | unknown |  |
| `Config_AC_Volts` | `:CONFigure:VOLTage:AC <range>,<resolution>` | numeric |  |
| `Config_DC_Volts` | `:CONFigure:VOLTage:DC <range>,<resolution>` | numeric |  |

### nab (75)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Get_Ese` | `*ESE?` |  | yes |
| `Get_Esr` | `*ESR?` |  | yes |
| `Read_IDN` | `*IDN?` |  |  |
| `Get_Opc` | `*OPC?` |  | yes |
| `Get_Psc` | `*PSC?` |  | yes |
| `Get_Sre` | `*SRE?` |  | yes |
| `Get_Stb` | `*STB?` |  | yes |
| `Get_Tst` | `*TST?` |  | yes |
| `Get_Average_Average` | `:CALCulate:AVERage:AVERage?` |  | yes |
| `Query_Average` | `:CALCulate:AVERage:AVERage?` |  |  |
| `Get_Average_Count` | `:CALCulate:AVERage:COUNt?` |  | yes |
| `Get_Calculate_Average_Count` | `CALCulate:AVERage:COUNt?` |  | yes |
| `Query_Max` | `:CALCulate:AVERage:MAXimum?` |  |  |
| `Query_Min` | `:CALCulate:AVERage:MINimum?` |  |  |
| `Get_Math_Stats` | `:CALCulate:AVERage:MINimum?;:CALCulate:AVERage:MAXimum?;:CALCulate:AVERage:AVERage?` |  | yes |
| `Get_Calculate_Db_Reference` | `CALCulate:DB:REFerence?` |  | yes |
| `Get_Db_Reference` | `:CALCulate:DB:REFerence?` |  | yes |
| `Get_Calculate_Function` | `CALCulate:FUNCtion?` |  | yes |
| `Get_Calculate_Limit_Lower` | `CALCulate:LIMit:LOWer?` |  | yes |
| `Get_Limit_Lower` | `:CALCulate:LIMit:LOWer?` |  | yes |
| `Get_Calculate_Limit_Upper` | `CALCulate:LIMit:UPPer?` |  | yes |
| `Get_Limit_Upper` | `:CALCulate:LIMit:UPPer?` |  | yes |
| `Get_Calculate_Null_Offset` | `CALCulate:NULL:OFFSet?` |  | yes |
| `Get_Null_Offset` | `:CALCulate:NULL:OFFSet?` |  | yes |
| `Get_Calculate_State` | `CALCulate:STATe?` |  | yes |
| `Get_Calibration_Count` | `CALibration:COUNt?` |  | yes |
| `Get_Calibration_Secure_State` | `CALibration:SECure:STATe?` |  | yes |
| `Get_Secure_State` | `:CALibration:SECure:STATe?` |  | yes |
| `Get_Calibration_String` | `CALibration:STRing?` |  | yes |
| `Get_Calibration_Value` | `CALibration:VALue?` |  | yes |
| `Get_Data_Feed` | `DATA:FEED?` |  | yes |
| `Get_Data_Points` | `DATA:POINts?` |  | yes |
| `Get_Detector_Bandwidth` | `DETector:BANDwidth?` |  | yes |
| `Get_Display_Text` | `DISPlay:TEXT?` |  | yes |
| `Fetch_Existing` | `:FETCh?` |  |  |
| `Get_Frequency_Aperture` | `FREQuency:APERture?` |  | yes |
| `Get_Frequency_Voltage_Range` | `FREQuency:VOLTage:RANGe?` |  | yes |
| `Get_Fresistance_Nplcycles` | `FRESistance:NPLCycles?` |  | yes |
| `Get_Fresistance_Range` | `FRESistance:RANGe?` |  | yes |
| `Get_Fresistance_Resolution` | `FRESistance:RESolution?` |  | yes |
| `Get_Func` | `FUNCtion?` |  |  |
| `meter_reading` | `FUNCtion?;:READ?` |  |  |
| `Get_Measure_Continuity` | `MEASure:CONTinuity?` |  | yes |
| `Measure_DC_Current` | `:MEASure:CURRent:DC? <range>,<resolution>` | numeric |  |
| `Get_Measure_Diode` | `MEASure:DIODe?` |  | yes |
| `MEASure_Frequency` | `MEASure:FREQuency?` |  | yes |
| `Measure_Frequency` | `:MEASure:FREQuency? <range>,<resolution>` | numeric |  |
| `Get_Measure_Fresistance` | `MEASure:FRESistance?` |  | yes |
| `Get_Measure_Period` | `MEASure:PERiod?` |  | yes |
| `MEASure_Resistance` | `MEASure:RESistance?` |  |  |
| `Measure_Resistance_2Wire` | `:MEASure:RESistance? <range>,<resolution>` | numeric |  |
| `MEASure_Voltage_AC` | `MEASure:VOLTage:AC?` |  |  |
| `Measure_AC_Voltage` | `:MEASure:VOLTage:AC? <range>,<resolution>` | numeric |  |
| `MEASure_Voltage_DC` | `MEASure:VOLTage:DC?` |  |  |
| `Measure_DC_Voltage` | `:MEASure:VOLTage:DC? <range>,<resolution>` | numeric |  |
| `Get_Period_Aperture` | `PERiod:APERture?` |  | yes |
| `Get_Period_Voltage_Range` | `PERiod:VOLTage:RANGe?` |  | yes |
| `Get_Read_All` | `READ:ALL?` |  | yes |
| `Read_Next` | `:READ?` |  |  |
| `Get_Resolution_Nplcycles` | `RESistance:NPLCycles?` |  | yes |
| `Get_Resolution_Range` | `RESistance:RANGe?` |  | yes |
| `Get_Resolution_Resolution` | `RESistance:RESolution?` |  | yes |
| `Get_Route_Terminals` | `ROUTe:TERMinals?` |  | yes |
| `Get_Sample_Count` | `SAMP:COUN?` |  | yes |
| `Get_Questionable_Enable` | `:STATus:QUEStionable:ENABle?` |  | yes |
| `Get_State_Questionable_Enable` | `STATus:QUEStionable:ENABle?` |  | yes |
| `Get_Questionable_Event` | `:STATus:QUEStionable:EVENt?` |  | yes |
| `Get_State_Questionable_Event` | `STATus:QUEStionable:EVENt?` |  | yes |
| `Get_System_Beeper_State` | `SYSTem:BEEPer:STATe?` |  |  |
| `Read_Error` | `:SYSTem:ERRor?` |  |  |
| `Get_System_Version` | `SYSTem:VERSion?` |  | yes |
| `Get_Trigger_Count` | `TRIGger:COUNt?` |  | yes |
| `Get_Trigger_Delay` | `TRIGger:DELay?` |  | yes |
| `Get_Trigger_Source` | `TRIGger:SOURce?` |  | yes |
| `Get_Voltage_Range` | `VOLTage:RANGe?` |  | yes |
