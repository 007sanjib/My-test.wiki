mongodb://MaaS_Admin:mwwijJEI@krh60649.travp.net:27017/MaaS_Logging_Dev


db.getCollection('bi_maas_model_registry').find({"DOMAIN_STATUS":"ACTIVE", "DOMAIN_NAME": {$not: { $regex:"BI_BUSINESSCLASSIFICATION_MODEL"}} })

db.getCollection('cphsd_metrics_config').find({ "job_name": "Susan"})

db.getCollection('bi_maas_model_registry').find({"DOMAIN_NAME":"OSQAR"}).sort({"CREATED_TS":-1})

db.getCollection('cphsd_metrics_plotdata').find({job_id:"41a06f1700e4419fae5f3024d773a04b"})
db.getCollection('cphsd_metrics_plotdata').find({"plot_data.denom":0.0})

db.getCollection('bi_maas_test_results').find( { "TESTRESULTS.TEST_RESULT": "FAIL"  }  )

Friday, June 14, 2019
10:11 AM

db.getCollection('bi_maas_model_registry').find({"DOMAIN_NAME":"SCORE_UITEST"}).limit(1)
db.getCollection('bi_maas_model_registry').find({"DOMAIN_NAME":"OSQAR"}).sort({"CREATED_TS":-1}

db.getCollection('cphsd_metrics_plotdata').find({"job_id": "b6b9a48f0e9e4949868997c97c5a4a07", "PROFILE_INSTANCE_KEY": { $regex: /^auto_201901_3WY/ } })



db.getCollection('cphsd_metrics_plotdata').find({"job_id": "b6b9a48f0e9e4949868997c97c5a4a07"}).sort({"CREATED_TS":-1})

db.getCollection('cphsd_metrics_plotdata').find({"job_id": "b6b9a48f0e9e4949868997c97c5a4a07", "CREATED_TS": { $gt: new Date('2019-10-01')} })



db.getCollection('cphsd_metrics_config').find({"job_name":  {$regex:"cmp"},  "cphsd_job_parameters.date_var_format":  {$not:{$regex:"%d%b%Y"}} })


db.getCollection('cphsd_metrics_config').find({  "job_name":  {$regex:"CMP"} })



db.getCollection('cphsd_metrics_config').find({  "job_name":  {$regex:"TCX NA monitor"} })   
job_id : a1f639c780e04f84bb86159969b893a8


db.getCollectionNames()

CONNDEV - mongodb://MaaS_Admin:mwwijJEI@krh60649.travp.net:27017,krh60650.travp.net:27017,krh60653.travp.net:27017/MaaS_Logging_Dev?replicaSet=rs0&readPreference=secondary
 
CONNTEST - mongodb://MaaS_Admin:qvyaC8Ja@krh60649.travp.net:27017,krh60650.travp.net:27017,krh60653.travp.net:27017/MaaS_Logging_Test?replicaSet=rs0&readPreference=secondary
 
CONNMO - mongodb://MaaS_Admin:uFwQk6RJ@kmop0041.travp.net:27017,kmop0042.travp.net:27017,kmop0043.travp.net:27017/MaaS_Logging_MO?replicaSet=QA_Perf&readPreference=secondary
 
CONNPROD - mongodb://MaaS_Admin:nYZx5NVT@k0002061.travp.net:27017,k0002062.travp.net:27017,k0002063.travp.net:27017,tfxeopu4.travp.net:27017,tfxeopu5.travp.net:27017,tfxeopu6.travp.net:27017/MaaS_Logging_Prod?replicaSet=prodRS1&readPreference=secondary
