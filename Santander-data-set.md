# Column Mapping: Original Dataset to New Dataset

| Original Column          | New Column               |
|--------------------------|--------------------------|
| "fecha_dato"             | "report_date"            |
| "ncodpers"               | "customer_id"            |
| "ind_empleado"           | "employee_index"         |
| "pais_residencia"        | "country_residence"      |
| "sexo"                   | "gender"                 |
| "age"                    | "age"                    |
| "fecha_alta"             | "contract_start_date"    |
| "ind_nuevo"              | "new_customer_index"     |
| "antiguedad"             | "seniority_months"       |
| "indrel"                 | "primary_customer_status"|
| "ult_fec_cli_1t"         | "last_primary_customer_date" |
| "indrel_1mes"            | "customer_type_start_month" |
| "tiprel_1mes"            | "customer_relation_type" |
| "indresi"                | "residence_index"        |
| "indext"                 | "foreigner_index"        |
| "conyuemp"               | "spouse_employee_index"  |
| "canal_entrada"          | "join_channel"           |
| "indfall"                | "deceased_index"         |
| "tipodom"                | "address_type"           |
| "cod_prov"               | "province_code"          |
| "nomprov"                | "province_name"          |
| "ind_actividad_cliente"  | "activity_index"         |
| "renta"                  | "gross_income"           |
| "segmento"               | "customer_segment"       |
| "ind_ahor_fin_ult1"      | "saving_account"         |
| "ind_aval_fin_ult1"      | "guarantee"              |
| "ind_cco_fin_ult1"       | "current_account"        |
| "ind_cder_fin_ult1"      | "derivada_account"       |
| "ind_cno_fin_ult1"       | "payroll_account"        |
| "ind_ctju_fin_ult1"      | "junior_account"         |
| "ind_ctma_fin_ult1"      | "more_particular_account"|
| "ind_ctop_fin_ult1"      | "particular_account"     |
| "ind_ctpp_fin_ult1"      | "particular_plus_account"|
| "ind_deco_fin_ult1"      | "short_term_deposits"    |
| "ind_deme_fin_ult1"      | "medium_term_deposits"   |
| "ind_dela_fin_ult1"      | "long_term_deposits"     |
| "ind_ecue_fin_ult1"      | "e_account"              |
| "ind_fond_fin_ult1"      | "funds"                  |
| "ind_hip_fin_ult1"       | "mortgage"               |
| "ind_plan_fin_ult1"      | "pensions"               |
| "ind_pres_fin_ult1"      | "loans"                  |
| "ind_reca_fin_ult1"      | "taxes"                  |
| "ind_tjcr_fin_ult1"      | "credit_card"           |
| "ind_valo_fin_ult1"      | "securities"            |
| "ind_viv_fin_ult1"       | "home_account"           |
| "ind_nomina_ult1"        | "payroll"                |
| "ind_nom_pens_ult1"      | "pensions_payments"      |
| "ind_recibo_ult1"        | "direct_debit"           |

# Columns to Drop

The following columns are removed from the dataset:

- **ult_fec_cli_1t**
- **ind_actividad_cliente**
- **cod_prov**
- **conyuemp**
- **tipodom**



# Regional Classification of Provinces

## Combined Provinces into Regions

### Central
- **Provinces:**  
  - CIUDAD REAL  
  - SALAMANCA  
  - TOLEDO  
  - SEGOVIA  
  - MADRID  
  - GUADALAJARA  
  - ALBACETE  
  - SORIA  
  - CUENCA  
  - AVILA  

### Northern
- **Provinces:**  
  - ALAVA  
  - GIPUZKOA  
  - PALENCIA  
  - BURGOS  
  - NAVARRA  
  - CANTABRIA  
  - BIZKAIA  
  - RIOJA, LA  
  - ZARAGOZA  
  - TARRAGONA  
  - LERIDA  
  - HUESCA  

### Western
- **Provinces:**  
  - ZAMORA  
  - CACERES  
  - HUELVA  
  - BADAJOZ  
  - ASTURIAS  
  - LEON  
  - LUGO  
  - CORUÑA, A  
  - OURENSE  
  - VALLADOLID  
  - PONTEVEDRA  

### Eastern
- **Provinces:**  
  - VALENCIA  
  - TERUEL  
  - BALEARS, ILLES  
  - CASTELLON  
  - ALICANTE  
  - MURCIA  
  - ALMERIA  
  - BARCELONA  
  - GIRONA  

### Southern
- **Provinces:**  
  - CADIZ  
  - JAEN  
  - SEVILLA  
  - PALMAS, LAS  
  - CORDOBA  
  - GRANADA  
  - SANTA CRUZ DE TENERIFE  
  - MELILLA  
  - CEUTA  
  - MALAGA  



# Y Value Mappings: Merged Columns

### Loans
- **Columns Merged:**
  - "loans"
  - "pensions"

### Account
- **Columns Merged:**
  - "saving_account"
  - "current_account"
  - "derivada_account"
  - "payroll_account"
  - "junior_account"
  - "more_particular_account"
  - "particular_account"
  - "particular_plus_account"
  - "e_account"
  - "funds"
  - "home_account"

### Fixed Deposit
- **Columns Merged:**
  - "short_term_deposits"
  - "medium_term_deposits"
  - "long_term_deposits"

### Credit/Debit Card
- **Columns Merged:**
  - "credit_card"
  - "direct_debit"



