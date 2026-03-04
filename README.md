# TP Final - dbt + dvdrental

## Arquitectura

Source  
↓  
stg_*  
↓  
int_*  
↓  
dim_*  
↓  
fact_*  
↓  
agg_*  

## Esquema de resultados
analytics

## Modelo principal
- fact_payments (grano: payment_id)
- agg_sales_monthly
- obt_sales 

## Ejecutar

dbt debug
dbt build
dbt test
dbt docs generate