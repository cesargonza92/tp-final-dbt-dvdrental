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
fct_*  
↓  
obt_*  

## Esquema de resultados
analytics

## Modelo principal
- fct_payments 
- obt_rentals

## Ejecutar

dbt debug
dbt build
dbt test
dbt docs generate
