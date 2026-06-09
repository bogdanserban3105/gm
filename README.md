sap_hana_host = dbutils.secrets.get(scope="AZURE_KEY_VAULT", key="SAP-HANA-Host")
sap_hana_port = dbutils.secrets.get(scope="AZURE_KEY_VAULT", key="SAP-HANA-Port")
sap_hana_user = dbutils.secrets.get(scope="AZURE_KEY_VAULT", key="SAP-HANA-Username")
sap_hana_password = dbutils.secrets.get(scope="AZURE_KEY_VAULT", key="SAP-HANA-Password")
sap_hana_jdbc_url = f"jdbc:sap://{sap_hana_host}:{sap_hana_port}?encrypt=true&validateCertificate=false"

df = 
        spark.read.format("jdbc")
        .option("Driver", "com.sap.db.jdbc.Driver")
        .option("url", sap_hana_jdbc_url)
        .option("user", sap_hana_user)
        .option("password", sap_hana_password)
        .option("query", sql_query)
        .load()
      
