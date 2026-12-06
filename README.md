# مكتبة aegra_api للغة APL

مكتبة aegra_api للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `aegra_api`.

## التثبيت

```
عمار مكتبة تحميل aegra_api
```

أو من داخل مشروعك:

```apl
استورد aegra_api
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `aegra_api`، فلازم تكون متسطبة:

```
pip install aegra-api
```

## الكلمات اللي بتضيفها

**268 عنصراً عربياً** (الدوال: 267، الثوابت: 1).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `ايجرا_ابي_إعداد_اوث_إعداد` | `aegra_api.config.AuthConfig` | دالة |
| `ايجرا_ابي_إعداد_جلب_إعداد_دير` | `aegra_api.config.get_config_dir` | دالة |
| `ايجرا_ابي_إعداد_حمّل_إعداد` | `aegra_api.config.load_config` | دالة |
| `ايجرا_ابي_إعداد_حمّل_اوث_إعداد` | `aegra_api.config.load_auth_config` | دالة |
| `ايجرا_ابي_إعداد_حمّل_ستور_إعداد` | `aegra_api.config.load_store_config` | دالة |
| `ايجرا_ابي_إعداد_حمّل_هتب_إعداد` | `aegra_api.config.load_http_config` | دالة |
| `ايجرا_ابي_إعداد_ستور_إعداد` | `aegra_api.config.StoreConfig` | دالة |
| `ايجرا_ابي_إعداد_ستور_فهرس_إعداد` | `aegra_api.config.StoreIndexConfig` | دالة |
| `ايجرا_ابي_إعداد_كورس_إعداد` | `aegra_api.config.CorsConfig` | دالة |
| `ايجرا_ابي_إعداد_هتب_إعداد` | `aegra_api.config.HttpConfig` | دالة |
| `ايجرا_ابي_ابي_اسيستانتس_إنشاء_اسيستانت` | `aegra_api.api.assistants.create_assistant` | دالة |
| `ايجرا_ابي_ابي_اسيستانتس_احذف_اسيستانت` | `aegra_api.api.assistants.delete_assistant` | دالة |
| `ايجرا_ابي_ابي_اسيستانتس_جلب_اسيستانت` | `aegra_api.api.assistants.get_assistant` | دالة |
| `ايجرا_ابي_ابي_اسيستانتس_جلب_اسيستانت_جراف` | `aegra_api.api.assistants.get_assistant_graph` | دالة |
| `ايجرا_ابي_ابي_اسيستانتس_جلب_اسيستانت_ستشيماس` | `aegra_api.api.assistants.get_assistant_schemas` | دالة |
| `ايجرا_ابي_ابي_اسيستانتس_جلب_اسيستانت_سوبجرافس` | `aegra_api.api.assistants.get_assistant_subgraphs` | دالة |
| `ايجرا_ابي_ابي_اسيستانتس_حدّث_اسيستانت` | `aegra_api.api.assistants.update_assistant` | دالة |
| `ايجرا_ابي_ابي_اسيستانتس_سيرتش_اسيستانتس` | `aegra_api.api.assistants.search_assistants` | دالة |
| `ايجرا_ابي_ابي_اسيستانتس_ضبط_اسيستانت_لاتيست` | `aegra_api.api.assistants.set_assistant_latest` | دالة |
| `ايجرا_ابي_ابي_اسيستانتس_عدد_اسيستانتس` | `aegra_api.api.assistants.count_assistants` | دالة |
| `ايجرا_ابي_ابي_اسيستانتس_قائمة_اسيستانت_فيرسيونس` | `aegra_api.api.assistants.list_assistant_versions` | دالة |
| `ايجرا_ابي_ابي_اسيستانتس_قائمة_اسيستانتس` | `aegra_api.api.assistants.list_assistants` | دالة |
| `ايجرا_ابي_ابي_ثريدس_إنشاء_ثريد` | `aegra_api.api.threads.create_thread` | دالة |
| `ايجرا_ابي_ابي_ثريدس_احذف_ثريد` | `aegra_api.api.threads.delete_thread` | دالة |
| `ايجرا_ابي_ابي_ثريدس_جلب_ثريد` | `aegra_api.api.threads.get_thread` | دالة |
| `ايجرا_ابي_ابي_ثريدس_جلب_ثريد_حالة` | `aegra_api.api.threads.get_thread_state` | دالة |
| `ايجرا_ابي_ابي_ثريدس_جلب_ثريد_حالة_عند_تشيكبوينت` | `aegra_api.api.threads.get_thread_state_at_checkpoint` | دالة |
| `ايجرا_ابي_ابي_ثريدس_جلب_ثريد_حالة_عند_تشيكبوينت_بوست` | `aegra_api.api.threads.get_thread_state_at_checkpoint_post` | دالة |
| `ايجرا_ابي_ابي_ثريدس_جلب_ثريد_هيستوري_بوست` | `aegra_api.api.threads.get_thread_history_post` | دالة |
| `ايجرا_ابي_ابي_ثريدس_جلب_ثريد_هيستوري_جلب` | `aegra_api.api.threads.get_thread_history_get` | دالة |
| `ايجرا_ابي_ابي_ثريدس_حدّث_ثريد` | `aegra_api.api.threads.update_thread` | دالة |
| `ايجرا_ابي_ابي_ثريدس_حدّث_ثريد_حالة` | `aegra_api.api.threads.update_thread_state` | دالة |
| `ايجرا_ابي_ابي_ثريدس_سيرتش_ثريدس` | `aegra_api.api.threads.search_threads` | دالة |
| `ايجرا_ابي_ابي_ثريدس_قائمة_ثريدس` | `aegra_api.api.threads.list_threads` | دالة |
| `ايجرا_ابي_ابي_رونس_إنشاء_اند_تدفق_شغّل` | `aegra_api.api.runs.create_and_stream_run` | دالة |
| `ايجرا_ابي_ابي_رونس_إنشاء_شغّل` | `aegra_api.api.runs.create_run` | دالة |
| `ايجرا_ابي_ابي_رونس_احذف_شغّل` | `aegra_api.api.runs.delete_run` | دالة |
| `ايجرا_ابي_ابي_رونس_اربط_شغّل` | `aegra_api.api.runs.join_run` | دالة |
| `ايجرا_ابي_ابي_رونس_انتظار_فور_شغّل` | `aegra_api.api.runs.wait_for_run` | دالة |
| `ايجرا_ابي_ابي_رونس_تدفق_شغّل` | `aegra_api.api.runs.stream_run` | دالة |
| `ايجرا_ابي_ابي_رونس_جلب_شغّل` | `aegra_api.api.runs.get_run` | دالة |
| `ايجرا_ابي_ابي_رونس_حدّث_ثريد_ميتاداتا` | `aegra_api.api.runs.update_thread_metadata` | دالة |
| `ايجرا_ابي_ابي_رونس_حدّث_شغّل` | `aegra_api.api.runs.update_run` | دالة |
| `ايجرا_ابي_ابي_رونس_حدّث_شغّل_ستاتوس` | `aegra_api.api.runs.update_run_status` | دالة |
| `ايجرا_ابي_ابي_رونس_ضبط_ثريد_ستاتوس` | `aegra_api.api.runs.set_thread_status` | دالة |
| `ايجرا_ابي_ابي_رونس_طبّق_كوماند_إلى_لانجراف` | `aegra_api.api.runs.map_command_to_langgraph` | دالة |
| `ايجرا_ابي_ابي_رونس_قائمة_رونس` | `aegra_api.api.runs.list_runs` | دالة |
| `ايجرا_ابي_ابي_رونس_كانسيل_شغّل_يندبوينت` | `aegra_api.api.runs.cancel_run_endpoint` | دالة |
| `ايجرا_ابي_ابي_رونس_يكسيكوت_شغّل_اسينك` | `aegra_api.api.runs.execute_run_async` | دالة |
| `ايجرا_ابي_ابي_ستور_ابلي_وسير_ناميسباك_سكوبينج` | `aegra_api.api.store.apply_user_namespace_scoping` | دالة |
| `ايجرا_ابي_ابي_ستور_احذف_ستور_عنصر` | `aegra_api.api.store.delete_store_item` | دالة |
| `ايجرا_ابي_ابي_ستور_بوت_ستور_عنصر` | `aegra_api.api.store.put_store_item` | دالة |
| `ايجرا_ابي_ابي_ستور_جلب_ستور_عنصر` | `aegra_api.api.store.get_store_item` | دالة |
| `ايجرا_ابي_ابي_ستور_سيرتش_ستور_عناصر` | `aegra_api.api.store.search_store_items` | دالة |
| `ايجرا_ابي_ابي_ستور_قائمة_ناميسباسيس` | `aegra_api.api.store.list_namespaces` | دالة |
| `ايجرا_ابي_سيتينجس_اب_سيتينجس` | `aegra_api.settings.AppSettings` | دالة |
| `ايجرا_ابي_سيتينجس_بارس_لوير` | `aegra_api.settings.parse_lower` | دالة |
| `ايجرا_ابي_سيتينجس_بارس_وبير` | `aegra_api.settings.parse_upper` | دالة |
| `ايجرا_ابي_سيتينجس_بول_سيتينجس` | `aegra_api.settings.PoolSettings` | دالة |
| `ايجرا_ابي_سيتينجس_داتاباس_سيتينجس` | `aegra_api.settings.DatabaseSettings` | دالة |
| `ايجرا_ابي_سيتينجس_سيتينجس` | `aegra_api.settings.Settings` | دالة |
| `ايجرا_ابي_سيتينجس_وبسيرفابيليتي_سيتينجس` | `aegra_api.settings.ObservabilitySettings` | دالة |
| `ايجرا_ابي_سيتينجس_ينف_أساس` | `aegra_api.settings.EnvBase` | دالة |
| `ايجرا_ابي_سيرفيسيس_أساس_بروكير_أساس_بروكير_ماناجير` | `aegra_api.services.base_broker.BaseBrokerManager` | دالة |
| `ايجرا_ابي_سيرفيسيس_أساس_بروكير_أساس_بروكير_ماناجير_إيقاف_كلينوب_تاسك` | `aegra_api.services.base_broker.BaseBrokerManager.stop_cleanup_task` | دالة |
| `ايجرا_ابي_سيرفيسيس_أساس_بروكير_أساس_بروكير_ماناجير_بدء_كلينوب_تاسك` | `aegra_api.services.base_broker.BaseBrokerManager.start_cleanup_task` | دالة |
| `ايجرا_ابي_سيرفيسيس_أساس_بروكير_أساس_بروكير_ماناجير_جلب_بروكير` | `aegra_api.services.base_broker.BaseBrokerManager.get_broker` | دالة |
| `ايجرا_ابي_سيرفيسيس_أساس_بروكير_أساس_بروكير_ماناجير_جلب_ور_إنشاء_بروكير` | `aegra_api.services.base_broker.BaseBrokerManager.get_or_create_broker` | دالة |
| `ايجرا_ابي_سيرفيسيس_أساس_بروكير_أساس_بروكير_ماناجير_كلينوب_بروكير` | `aegra_api.services.base_broker.BaseBrokerManager.cleanup_broker` | دالة |
| `ايجرا_ابي_سيرفيسيس_أساس_بروكير_أساس_شغّل_بروكير` | `aegra_api.services.base_broker.BaseRunBroker` | دالة |
| `ايجرا_ابي_سيرفيسيس_أساس_بروكير_أساس_شغّل_بروكير_بوت` | `aegra_api.services.base_broker.BaseRunBroker.put` | دالة |
| `ايجرا_ابي_سيرفيسيس_أساس_بروكير_أساس_شغّل_بروكير_مارك_فينيشيد` | `aegra_api.services.base_broker.BaseRunBroker.mark_finished` | دالة |
| `ايجرا_ابي_سيرفيسيس_أساس_بروكير_أساس_شغّل_بروكير_هل_فينيشيد` | `aegra_api.services.base_broker.BaseRunBroker.is_finished` | دالة |
| `ايجرا_ابي_سيرفيسيس_أساس_بروكير_أساس_شغّل_بروكير_يتير` | `aegra_api.services.base_broker.BaseRunBroker.aiter` | دالة |
| `ايجرا_ابي_سيرفيسيس_اسيستانت_سيرفيك_إلى_بيدانتيك` | `aegra_api.services.assistant_service.to_pydantic` | دالة |
| `ايجرا_ابي_سيرفيسيس_اسيستانت_سيرفيك_اسيستانت_سيرفيك` | `aegra_api.services.assistant_service.AssistantService` | دالة |
| `ايجرا_ابي_سيرفيسيس_اسيستانت_سيرفيك_اسيستانت_سيرفيك_إنشاء_اسيستانت` | `aegra_api.services.assistant_service.AssistantService.create_assistant` | دالة |
| `ايجرا_ابي_سيرفيسيس_اسيستانت_سيرفيك_اسيستانت_سيرفيك_احذف_اسيستانت` | `aegra_api.services.assistant_service.AssistantService.delete_assistant` | دالة |
| `ايجرا_ابي_سيرفيسيس_اسيستانت_سيرفيك_اسيستانت_سيرفيك_جلب_اسيستانت` | `aegra_api.services.assistant_service.AssistantService.get_assistant` | دالة |
| `ايجرا_ابي_سيرفيسيس_اسيستانت_سيرفيك_اسيستانت_سيرفيك_جلب_اسيستانت_جراف` | `aegra_api.services.assistant_service.AssistantService.get_assistant_graph` | دالة |
| `ايجرا_ابي_سيرفيسيس_اسيستانت_سيرفيك_اسيستانت_سيرفيك_جلب_اسيستانت_ستشيماس` | `aegra_api.services.assistant_service.AssistantService.get_assistant_schemas` | دالة |
| `ايجرا_ابي_سيرفيسيس_اسيستانت_سيرفيك_اسيستانت_سيرفيك_جلب_اسيستانت_سوبجرافس` | `aegra_api.services.assistant_service.AssistantService.get_assistant_subgraphs` | دالة |
| `ايجرا_ابي_سيرفيسيس_اسيستانت_سيرفيك_اسيستانت_سيرفيك_حدّث_اسيستانت` | `aegra_api.services.assistant_service.AssistantService.update_assistant` | دالة |
| `ايجرا_ابي_سيرفيسيس_اسيستانت_سيرفيك_اسيستانت_سيرفيك_سيرتش_اسيستانتس` | `aegra_api.services.assistant_service.AssistantService.search_assistants` | دالة |
| `ايجرا_ابي_سيرفيسيس_اسيستانت_سيرفيك_اسيستانت_سيرفيك_ضبط_اسيستانت_لاتيست` | `aegra_api.services.assistant_service.AssistantService.set_assistant_latest` | دالة |
| `ايجرا_ابي_سيرفيسيس_اسيستانت_سيرفيك_اسيستانت_سيرفيك_عدد_اسيستانتس` | `aegra_api.services.assistant_service.AssistantService.count_assistants` | دالة |
| `ايجرا_ابي_سيرفيسيس_اسيستانت_سيرفيك_اسيستانت_سيرفيك_قائمة_اسيستانت_فيرسيونس` | `aegra_api.services.assistant_service.AssistantService.list_assistant_versions` | دالة |
| `ايجرا_ابي_سيرفيسيس_اسيستانت_سيرفيك_اسيستانت_سيرفيك_قائمة_اسيستانتس` | `aegra_api.services.assistant_service.AssistantService.list_assistants` | دالة |
| `ايجرا_ابي_سيرفيسيس_اسيستانت_سيرفيك_جلب_اسيستانت_سيرفيك` | `aegra_api.services.assistant_service.get_assistant_service` | دالة |
| `ايجرا_ابي_سيرفيسيس_بروكير_بروكير_ماناجير` | `aegra_api.services.broker.BrokerManager` | دالة |
| `ايجرا_ابي_سيرفيسيس_بروكير_بروكير_ماناجير_إيقاف_كلينوب_تاسك` | `aegra_api.services.broker.BrokerManager.stop_cleanup_task` | دالة |
| `ايجرا_ابي_سيرفيسيس_بروكير_بروكير_ماناجير_احذف_بروكير` | `aegra_api.services.broker.BrokerManager.remove_broker` | دالة |
| `ايجرا_ابي_سيرفيسيس_بروكير_بروكير_ماناجير_بدء_كلينوب_تاسك` | `aegra_api.services.broker.BrokerManager.start_cleanup_task` | دالة |
| `ايجرا_ابي_سيرفيسيس_بروكير_بروكير_ماناجير_جلب_بروكير` | `aegra_api.services.broker.BrokerManager.get_broker` | دالة |
| `ايجرا_ابي_سيرفيسيس_بروكير_بروكير_ماناجير_جلب_ور_إنشاء_بروكير` | `aegra_api.services.broker.BrokerManager.get_or_create_broker` | دالة |
| `ايجرا_ابي_سيرفيسيس_بروكير_بروكير_ماناجير_كلينوب_بروكير` | `aegra_api.services.broker.BrokerManager.cleanup_broker` | دالة |
| `ايجرا_ابي_سيرفيسيس_بروكير_شغّل_بروكير` | `aegra_api.services.broker.RunBroker` | دالة |
| `ايجرا_ابي_سيرفيسيس_بروكير_شغّل_بروكير_بوت` | `aegra_api.services.broker.RunBroker.put` | دالة |
| `ايجرا_ابي_سيرفيسيس_بروكير_شغّل_بروكير_جلب_اج` | `aegra_api.services.broker.RunBroker.get_age` | دالة |
| `ايجرا_ابي_سيرفيسيس_بروكير_شغّل_بروكير_مارك_فينيشيد` | `aegra_api.services.broker.RunBroker.mark_finished` | دالة |
| `ايجرا_ابي_سيرفيسيس_بروكير_شغّل_بروكير_هل_فينيشيد` | `aegra_api.services.broker.RunBroker.is_finished` | دالة |
| `ايجرا_ابي_سيرفيسيس_بروكير_شغّل_بروكير_هل_يمبتي` | `aegra_api.services.broker.RunBroker.is_empty` | دالة |
| `ايجرا_ابي_سيرفيسيس_بروكير_شغّل_بروكير_يتير` | `aegra_api.services.broker.RunBroker.aiter` | دالة |
| `ايجرا_ابي_سيرفيسيس_ثريد_حالة_سيرفيك_ثريد_حالة_سيرفيك` | `aegra_api.services.thread_state_service.ThreadStateService` | دالة |
| `ايجرا_ابي_سيرفيسيس_ثريد_حالة_سيرفيك_ثريد_حالة_سيرفيك_كونفيرت_سنابشوت_إلى_ثريد_حالة` | `aegra_api.services.thread_state_service.ThreadStateService.convert_snapshot_to_thread_state` | دالة |
| `ايجرا_ابي_سيرفيسيس_ثريد_حالة_سيرفيك_ثريد_حالة_سيرفيك_كونفيرت_سنابشوتس_إلى_ثريد_ستاتيس` | `aegra_api.services.thread_state_service.ThreadStateService.convert_snapshots_to_thread_states` | دالة |
| `ايجرا_ابي_سيرفيسيس_جراف_ستريمينج_تدفق_جراف_يفينتس` | `aegra_api.services.graph_streaming.stream_graph_events` | دالة |
| `ايجرا_ابي_سيرفيسيس_ستريمينج_سيرفيك_ستريمينج_سيرفيك` | `aegra_api.services.streaming_service.StreamingService` | دالة |
| `ايجرا_ابي_سيرفيسيس_ستريمينج_سيرفيك_ستريمينج_سيرفيك_بوت_إلى_بروكير` | `aegra_api.services.streaming_service.StreamingService.put_to_broker` | دالة |
| `ايجرا_ابي_سيرفيسيس_ستريمينج_سيرفيك_ستريمينج_سيرفيك_تدفق_شغّل_يكسيكوتيون` | `aegra_api.services.streaming_service.StreamingService.stream_run_execution` | دالة |
| `ايجرا_ابي_سيرفيسيس_ستريمينج_سيرفيك_ستريمينج_سيرفيك_ستور_يفينت_فروم_راو` | `aegra_api.services.streaming_service.StreamingService.store_event_from_raw` | دالة |
| `ايجرا_ابي_سيرفيسيس_ستريمينج_سيرفيك_ستريمينج_سيرفيك_سيجنال_شغّل_خطأ` | `aegra_api.services.streaming_service.StreamingService.signal_run_error` | دالة |
| `ايجرا_ابي_سيرفيسيس_ستريمينج_سيرفيك_ستريمينج_سيرفيك_سيجنال_شغّل_كانسيليد` | `aegra_api.services.streaming_service.StreamingService.signal_run_cancelled` | دالة |
| `ايجرا_ابي_سيرفيسيس_ستريمينج_سيرفيك_ستريمينج_سيرفيك_كانسيل_شغّل` | `aegra_api.services.streaming_service.StreamingService.cancel_run` | دالة |
| `ايجرا_ابي_سيرفيسيس_ستريمينج_سيرفيك_ستريمينج_سيرفيك_كلينوب_شغّل` | `aegra_api.services.streaming_service.StreamingService.cleanup_run` | دالة |
| `ايجرا_ابي_سيرفيسيس_ستريمينج_سيرفيك_ستريمينج_سيرفيك_هل_شغّل_ستريمينج` | `aegra_api.services.streaming_service.StreamingService.is_run_streaming` | دالة |
| `ايجرا_ابي_سيرفيسيس_ستريمينج_سيرفيك_ستريمينج_سيرفيك_ينتيروبت_شغّل` | `aegra_api.services.streaming_service.StreamingService.interrupt_run` | دالة |
| `ايجرا_ابي_سيرفيسيس_لانجراف_سيرفيك_إنشاء_ثريد_إعداد` | `aegra_api.services.langgraph_service.create_thread_config` | دالة |
| `ايجرا_ابي_سيرفيسيس_لانجراف_سيرفيك_إنشاء_شغّل_إعداد` | `aegra_api.services.langgraph_service.create_run_config` | دالة |
| `ايجرا_ابي_سيرفيسيس_لانجراف_سيرفيك_جلب_لانجراف_سيرفيك` | `aegra_api.services.langgraph_service.get_langgraph_service` | دالة |
| `ايجرا_ابي_سيرفيسيس_لانجراف_سيرفيك_لانج_جراف_سيرفيك` | `aegra_api.services.langgraph_service.LangGraphService` | دالة |
| `ايجرا_ابي_سيرفيسيس_لانجراف_سيرفيك_لانج_جراف_سيرفيك_جلب_إعداد` | `aegra_api.services.langgraph_service.LangGraphService.get_config` | دالة |
| `ايجرا_ابي_سيرفيسيس_لانجراف_سيرفيك_لانج_جراف_سيرفيك_جلب_جراف` | `aegra_api.services.langgraph_service.LangGraphService.get_graph` | دالة |
| `ايجرا_ابي_سيرفيسيس_لانجراف_سيرفيك_لانج_جراف_سيرفيك_جلب_جراف_فور_فاليداتيون` | `aegra_api.services.langgraph_service.LangGraphService.get_graph_for_validation` | دالة |
| `ايجرا_ابي_سيرفيسيس_لانجراف_سيرفيك_لانج_جراف_سيرفيك_جلب_ديبيندينسيس` | `aegra_api.services.langgraph_service.LangGraphService.get_dependencies` | دالة |
| `ايجرا_ابي_سيرفيسيس_لانجراف_سيرفيك_لانج_جراف_سيرفيك_جلب_هتب_إعداد` | `aegra_api.services.langgraph_service.LangGraphService.get_http_config` | دالة |
| `ايجرا_ابي_سيرفيسيس_لانجراف_سيرفيك_لانج_جراف_سيرفيك_قائمة_جرافس` | `aegra_api.services.langgraph_service.LangGraphService.list_graphs` | دالة |
| `ايجرا_ابي_سيرفيسيس_لانجراف_سيرفيك_لانج_جراف_سيرفيك_ينفاليدات_ذاكرة_مؤقتة` | `aegra_api.services.langgraph_service.LangGraphService.invalidate_cache` | دالة |
| `ايجرا_ابي_سيرفيسيس_لانجراف_سيرفيك_لانج_جراف_سيرفيك_ينيتياليز` | `aegra_api.services.langgraph_service.LangGraphService.initialize` | دالة |
| `ايجرا_ابي_سيرفيسيس_لانجراف_سيرفيك_ينجيكت_وسير_كونتيكست` | `aegra_api.services.langgraph_service.inject_user_context` | دالة |
| `ايجرا_ابي_سيرفيسيس_يفينت_ستور_ستور_س_يفينت` | `aegra_api.services.event_store.store_sse_event` | دالة |
| `ايجرا_ابي_سيرفيسيس_يفينت_ستور_يفينت_ستور` | `aegra_api.services.event_store.EventStore` | دالة |
| `ايجرا_ابي_سيرفيسيس_يفينت_ستور_يفينت_ستور_إيقاف_كلينوب_تاسك` | `aegra_api.services.event_store.EventStore.stop_cleanup_task` | دالة |
| `ايجرا_ابي_سيرفيسيس_يفينت_ستور_يفينت_ستور_بدء_كلينوب_تاسك` | `aegra_api.services.event_store.EventStore.start_cleanup_task` | دالة |
| `ايجرا_ابي_سيرفيسيس_يفينت_ستور_يفينت_ستور_جلب_شغّل_معلومات` | `aegra_api.services.event_store.EventStore.get_run_info` | دالة |
| `ايجرا_ابي_سيرفيسيس_يفينت_ستور_يفينت_ستور_جلب_كل_يفينتس` | `aegra_api.services.event_store.EventStore.get_all_events` | دالة |
| `ايجرا_ابي_سيرفيسيس_يفينت_ستور_يفينت_ستور_جلب_يفينتس_سينك` | `aegra_api.services.event_store.EventStore.get_events_since` | دالة |
| `ايجرا_ابي_سيرفيسيس_يفينت_ستور_يفينت_ستور_ستور_يفينت` | `aegra_api.services.event_store.EventStore.store_event` | دالة |
| `ايجرا_ابي_سيرفيسيس_يفينت_ستور_يفينت_ستور_كلينوب_يفينتس` | `aegra_api.services.event_store.EventStore.cleanup_events` | دالة |
| `ايجرا_ابي_سيرفيسيس_يفينت_كونفيرتير_يفينت_كونفيرتير` | `aegra_api.services.event_converter.EventConverter` | دالة |
| `ايجرا_ابي_سيرفيسيس_يفينت_كونفيرتير_يفينت_كونفيرتير_ضبط_سوبجرافس` | `aegra_api.services.event_converter.EventConverter.set_subgraphs` | دالة |
| `ايجرا_ابي_سيرفيسيس_يفينت_كونفيرتير_يفينت_كونفيرتير_كونفيرت_راو_إلى_س` | `aegra_api.services.event_converter.EventConverter.convert_raw_to_sse` | دالة |
| `ايجرا_ابي_سيرفيسيس_يفينت_كونفيرتير_يفينت_كونفيرتير_كونفيرت_ستوريد_إلى_س` | `aegra_api.services.event_converter.EventConverter.convert_stored_to_sse` | دالة |
| `ايجرا_ابي_كور_اب_لودير_حمّل_كوستوم_اب` | `aegra_api.core.app_loader.load_custom_app` | دالة |
| `ايجرا_ابي_كور_اوث_ديبس_جلب_كورينت_وسير` | `aegra_api.core.auth_deps.get_current_user` | دالة |
| `ايجرا_ابي_كور_اوث_ديبس_جلب_وسير_يد` | `aegra_api.core.auth_deps.get_user_id` | دالة |
| `ايجرا_ابي_كور_اوث_ديبس_ريكوير_اوث` | `aegra_api.core.auth_deps.require_auth` | دالة |
| `ايجرا_ابي_كور_اوث_ديبس_ريكوير_اوثينتيكاتيد` | `aegra_api.core.auth_deps.require_authenticated` | دالة |
| `ايجرا_ابي_كور_اوث_ديبس_ريكوير_بيرميسيون` | `aegra_api.core.auth_deps.require_permission` | دالة |
| `ايجرا_ابي_كور_اوث_كتكس_جلب_اوث_كتكس` | `aegra_api.core.auth_ctx.get_auth_ctx` | دالة |
| `ايجرا_ابي_كور_اوث_كتكس_ويث_اوث_كتكس` | `aegra_api.core.auth_ctx.with_auth_ctx` | دالة |
| `ايجرا_ابي_كور_اوث_ميدليوار_جلب_اوث_باكيند` | `aegra_api.core.auth_middleware.get_auth_backend` | دالة |
| `ايجرا_ابي_كور_اوث_ميدليوار_عند_اوث_خطأ` | `aegra_api.core.auth_middleware.on_auth_error` | دالة |
| `ايجرا_ابي_كور_اوث_ميدليوار_لانج_جراف_اوث_باكيند` | `aegra_api.core.auth_middleware.LangGraphAuthBackend` | دالة |
| `ايجرا_ابي_كور_اوث_ميدليوار_لانج_جراف_اوث_باكيند_اوثينتيكات` | `aegra_api.core.auth_middleware.LangGraphAuthBackend.authenticate` | دالة |
| `ايجرا_ابي_كور_اوث_ميدليوار_لانج_جراف_وسير` | `aegra_api.core.auth_middleware.LangGraphUser` | دالة |
| `ايجرا_ابي_كور_اوث_ميدليوار_لانج_جراف_وسير_إلى_قاموس` | `aegra_api.core.auth_middleware.LangGraphUser.to_dict` | دالة |
| `ايجرا_ابي_كور_اوث_هاندليرس_اوث_كونتيكست_غلاف` | `aegra_api.core.auth_handlers.AuthContextWrapper` | دالة |
| `ايجرا_ابي_كور_اوث_هاندليرس_اوث_كونتيكست_غلاف_إلى_لانجراف_كونتيكست` | `aegra_api.core.auth_handlers.AuthContextWrapper.to_langgraph_context` | دالة |
| `ايجرا_ابي_كور_اوث_هاندليرس_بويلد_اوث_كونتيكست` | `aegra_api.core.auth_handlers.build_auth_context` | دالة |
| `ايجرا_ابي_كور_اوث_هاندليرس_هاندل_يفينت` | `aegra_api.core.auth_handlers.handle_event` | دالة |
| `ايجرا_ابي_كور_داتاباس_داتاباس_ماناجير` | `aegra_api.core.database.DatabaseManager` | دالة |
| `ايجرا_ابي_كور_داتاباس_داتاباس_ماناجير_أغلق` | `aegra_api.core.database.DatabaseManager.close` | دالة |
| `ايجرا_ابي_كور_داتاباس_داتاباس_ماناجير_جلب_تشيكبوينتير` | `aegra_api.core.database.DatabaseManager.get_checkpointer` | دالة |
| `ايجرا_ابي_كور_داتاباس_داتاباس_ماناجير_جلب_ستور` | `aegra_api.core.database.DatabaseManager.get_store` | دالة |
| `ايجرا_ابي_كور_داتاباس_داتاباس_ماناجير_جلب_ينجين` | `aegra_api.core.database.DatabaseManager.get_engine` | دالة |
| `ايجرا_ابي_كور_داتاباس_داتاباس_ماناجير_ينيتياليز` | `aegra_api.core.database.DatabaseManager.initialize` | دالة |
| `ايجرا_ابي_كور_راوت_ميرجير_ميرج_استثناء_هاندليرس` | `aegra_api.core.route_merger.merge_exception_handlers` | دالة |
| `ايجرا_ابي_كور_راوت_ميرجير_ميرج_ليفيسبانس` | `aegra_api.core.route_merger.merge_lifespans` | دالة |
| `ايجرا_ابي_كور_س_SSE_يفينت` | `aegra_api.core.sse.SSEEvent` | دالة |
| `ايجرا_ابي_كور_س_SSE_يفينت_فورمات` | `aegra_api.core.sse.SSEEvent.format` | دالة |
| `ايجرا_ابي_كور_س_إنشاء_خطأ_يفينت` | `aegra_api.core.sse.create_error_event` | دالة |
| `ايجرا_ابي_كور_س_إنشاء_ديبوج_يفينت` | `aegra_api.core.sse.create_debug_event` | دالة |
| `ايجرا_ابي_كور_س_إنشاء_ميتاداتا_يفينت` | `aegra_api.core.sse.create_metadata_event` | دالة |
| `ايجرا_ابي_كور_س_إنشاء_ميساجيس_يفينت` | `aegra_api.core.sse.create_messages_event` | دالة |
| `ايجرا_ابي_كور_س_إنشاء_نهاية_يفينت` | `aegra_api.core.sse.create_end_event` | دالة |
| `ايجرا_ابي_كور_س_جلب_س_هيديرس` | `aegra_api.core.sse.get_sse_headers` | دالة |
| `ايجرا_ابي_كور_س_فورمات_س_ميساج` | `aegra_api.core.sse.format_sse_message` | دالة |
| `ايجرا_ابي_كور_س_فورمات_س_يفينت` | `aegra_api.core.sse.format_sse_event` | دالة |
| `ايجرا_ابي_كور_سيرياليزيرس_أساس_سيرياليزاتيون_خطأ` | `aegra_api.core.serializers.base.SerializationError` | دالة |
| `ايجرا_ابي_كور_سيرياليزيرس_أساس_سيرياليزير` | `aegra_api.core.serializers.base.Serializer` | دالة |
| `ايجرا_ابي_كور_سيرياليزيرس_أساس_سيرياليزير_سيرياليز` | `aegra_api.core.serializers.base.Serializer.serialize` | دالة |
| `ايجرا_ابي_كور_سيرياليزيرس_جينيرال_جينيرال_سيرياليزير` | `aegra_api.core.serializers.general.GeneralSerializer` | دالة |
| `ايجرا_ابي_كور_سيرياليزيرس_جينيرال_جينيرال_سيرياليزير_سيرياليز` | `aegra_api.core.serializers.general.GeneralSerializer.serialize` | دالة |
| `ايجرا_ابي_كور_سيرياليزيرس_لانجراف_لانج_جراف_سيرياليزير` | `aegra_api.core.serializers.langgraph.LangGraphSerializer` | دالة |
| `ايجرا_ابي_كور_سيرياليزيرس_لانجراف_لانج_جراف_سيرياليزير_سيرياليز` | `aegra_api.core.serializers.langgraph.LangGraphSerializer.serialize` | دالة |
| `ايجرا_ابي_كور_سيرياليزيرس_لانجراف_لانج_جراف_سيرياليزير_سيرياليز_تاسك` | `aegra_api.core.serializers.langgraph.LangGraphSerializer.serialize_task` | دالة |
| `ايجرا_ابي_كور_سيرياليزيرس_لانجراف_لانج_جراف_سيرياليزير_سيرياليز_ينتيروبت` | `aegra_api.core.serializers.langgraph.LangGraphSerializer.serialize_interrupt` | دالة |
| `ايجرا_ابي_كور_سيرياليزيرس_لانجراف_لانج_جراف_سيرياليزير_يكستراكت_تاسكس_فروم_سنابشوت` | `aegra_api.core.serializers.langgraph.LangGraphSerializer.extract_tasks_from_snapshot` | دالة |
| `ايجرا_ابي_كور_سيرياليزيرس_لانجراف_لانج_جراف_سيرياليزير_يكستراكت_ينتيروبتس_فروم_سنابشوت` | `aegra_api.core.serializers.langgraph.LangGraphSerializer.extract_interrupts_from_snapshot` | دالة |
| `ايجرا_ابي_كور_ميجراتيونس_جد_اليمبيك_يني` | `aegra_api.core.migrations.find_alembic_ini` | دالة |
| `ايجرا_ابي_كور_ميجراتيونس_جلب_اليمبيك_إعداد` | `aegra_api.core.migrations.get_alembic_config` | دالة |
| `ايجرا_ابي_كور_ميجراتيونس_شغّل_ميجراتيونس` | `aegra_api.core.migrations.run_migrations` | دالة |
| `ايجرا_ابي_كور_ميجراتيونس_شغّل_ميجراتيونس_اسينك` | `aegra_api.core.migrations.run_migrations_async` | دالة |
| `ايجرا_ابي_كور_هيلث_ريدينيس_تشيك` | `aegra_api.core.health.readiness_check` | دالة |
| `ايجرا_ابي_كور_هيلث_ليفينيس_تشيك` | `aegra_api.core.health.liveness_check` | دالة |
| `ايجرا_ابي_كور_هيلث_معلومات` | `aegra_api.core.health.info` | دالة |
| `ايجرا_ابي_كور_هيلث_معلومات_ريسبونس` | `aegra_api.core.health.InfoResponse` | دالة |
| `ايجرا_ابي_كور_هيلث_هيلث_تشيك` | `aegra_api.core.health.health_check` | دالة |
| `ايجرا_ابي_كور_هيلث_هيلث_ريسبونس` | `aegra_api.core.health.HealthResponse` | دالة |
| `ايجرا_ابي_كور_ورم_اسيستانت` | `aegra_api.core.orm.Assistant` | دالة |
| `ايجرا_ابي_كور_ورم_اسيستانت_فيرسيون` | `aegra_api.core.orm.AssistantVersion` | دالة |
| `ايجرا_ابي_كور_ورم_ثريد` | `aegra_api.core.orm.Thread` | دالة |
| `ايجرا_ابي_كور_ورم_جلب_سيسيون` | `aegra_api.core.orm.get_session` | دالة |
| `ايجرا_ابي_كور_ورم_شغّل` | `aegra_api.core.orm.Run` | دالة |
| `ايجرا_ابي_كور_ورم_شغّل_يفينت` | `aegra_api.core.orm.RunEvent` | دالة |
| `ايجرا_ابي_موديلس_اسيستانتس_اجينت_ستشيماس` | `aegra_api.models.assistants.AgentSchemas` | دالة |
| `ايجرا_ابي_موديلس_اسيستانتس_اسيستانت` | `aegra_api.models.assistants.Assistant` | دالة |
| `ايجرا_ابي_موديلس_اسيستانتس_اسيستانت_إنشاء` | `aegra_api.models.assistants.AssistantCreate` | دالة |
| `ايجرا_ابي_موديلس_اسيستانتس_اسيستانت_حدّث` | `aegra_api.models.assistants.AssistantUpdate` | دالة |
| `ايجرا_ابي_موديلس_اسيستانتس_اسيستانت_سيرتش_ريكويست` | `aegra_api.models.assistants.AssistantSearchRequest` | دالة |
| `ايجرا_ابي_موديلس_اسيستانتس_اسيستانت_قائمة` | `aegra_api.models.assistants.AssistantList` | دالة |
| `ايجرا_ابي_موديلس_اوث_اوث_كونتيكست` | `aegra_api.models.auth.AuthContext` | دالة |
| `ايجرا_ابي_موديلس_اوث_توكين_بيلود` | `aegra_api.models.auth.TokenPayload` | دالة |
| `ايجرا_ابي_موديلس_اوث_وسير` | `aegra_api.models.auth.User` | دالة |
| `ايجرا_ابي_موديلس_اوث_وسير_إلى_قاموس` | `aegra_api.models.auth.User.to_dict` | دالة |
| `ايجرا_ابي_موديلس_ثريدس_ثريد` | `aegra_api.models.threads.Thread` | دالة |
| `ايجرا_ابي_موديلس_ثريدس_ثريد_إنشاء` | `aegra_api.models.threads.ThreadCreate` | دالة |
| `ايجرا_ابي_موديلس_ثريدس_ثريد_تشيكبوينت` | `aegra_api.models.threads.ThreadCheckpoint` | دالة |
| `ايجرا_ابي_موديلس_ثريدس_ثريد_تشيكبوينت_بوست_ريكويست` | `aegra_api.models.threads.ThreadCheckpointPostRequest` | دالة |
| `ايجرا_ابي_موديلس_ثريدس_ثريد_حالة` | `aegra_api.models.threads.ThreadState` | دالة |
| `ايجرا_ابي_موديلس_ثريدس_ثريد_حالة_حدّث` | `aegra_api.models.threads.ThreadStateUpdate` | دالة |
| `ايجرا_ابي_موديلس_ثريدس_ثريد_حالة_حدّث_ريسبونس` | `aegra_api.models.threads.ThreadStateUpdateResponse` | دالة |
| `ايجرا_ابي_موديلس_ثريدس_ثريد_حدّث` | `aegra_api.models.threads.ThreadUpdate` | دالة |
| `ايجرا_ابي_موديلس_ثريدس_ثريد_سيرتش_ريسبونس` | `aegra_api.models.threads.ThreadSearchResponse` | دالة |
| `ايجرا_ابي_موديلس_ثريدس_ثريد_سيرتش_ريكويست` | `aegra_api.models.threads.ThreadSearchRequest` | دالة |
| `ايجرا_ابي_موديلس_ثريدس_ثريد_سيرتش_ريكويست_فاليدات_ستاتوس` | `aegra_api.models.threads.ThreadSearchRequest.validate_status` | دالة |
| `ايجرا_ابي_موديلس_ثريدس_ثريد_فاليدات_ستاتوس` | `aegra_api.models.threads.Thread.validate_status` | دالة |
| `ايجرا_ابي_موديلس_ثريدس_ثريد_قائمة` | `aegra_api.models.threads.ThreadList` | دالة |
| `ايجرا_ابي_موديلس_ثريدس_ثريد_هيستوري_ريكويست` | `aegra_api.models.threads.ThreadHistoryRequest` | دالة |
| `ايجرا_ابي_موديلس_رونس_شغّل` | `aegra_api.models.runs.Run` | دالة |
| `ايجرا_ابي_موديلس_رونس_شغّل_إنشاء` | `aegra_api.models.runs.RunCreate` | دالة |
| `ايجرا_ابي_موديلس_رونس_شغّل_إنشاء_فاليدات_ينبوت_كوماند_يكسكلوسيفيتي` | `aegra_api.models.runs.RunCreate.validate_input_command_exclusivity` | دالة |
| `ايجرا_ابي_موديلس_رونس_شغّل_ستاتوس` | `aegra_api.models.runs.RunStatus` | دالة |
| `ايجرا_ابي_موديلس_رونس_شغّل_فاليدات_ستاتوس` | `aegra_api.models.runs.Run.validate_status` | دالة |
| `ايجرا_ابي_موديلس_ستور_ستور_احذف_ريكويست` | `aegra_api.models.store.StoreDeleteRequest` | دالة |
| `ايجرا_ابي_موديلس_ستور_ستور_بوت_ريكويست` | `aegra_api.models.store.StorePutRequest` | دالة |
| `ايجرا_ابي_موديلس_ستور_ستور_بوت_ريكويست_فاليدات_قيمة_هل_قاموس` | `aegra_api.models.store.StorePutRequest.validate_value_is_dict` | دالة |
| `ايجرا_ابي_موديلس_ستور_ستور_جلب_ريسبونس` | `aegra_api.models.store.StoreGetResponse` | دالة |
| `ايجرا_ابي_موديلس_ستور_ستور_سيرتش_ريسبونس` | `aegra_api.models.store.StoreSearchResponse` | دالة |
| `ايجرا_ابي_موديلس_ستور_ستور_سيرتش_ريكويست` | `aegra_api.models.store.StoreSearchRequest` | دالة |
| `ايجرا_ابي_موديلس_ستور_ستور_عنصر` | `aegra_api.models.store.StoreItem` | دالة |
| `ايجرا_ابي_موديلس_ستور_ستور_قائمة_ناميسباسيس_ريسبونس` | `aegra_api.models.store.StoreListNamespacesResponse` | دالة |
| `ايجرا_ابي_موديلس_ستور_ستور_قائمة_ناميسباسيس_ريكويست` | `aegra_api.models.store.StoreListNamespacesRequest` | دالة |
| `ايجرا_ابي_موديلس_يرورس_اجينت_بروتوكول_خطأ` | `aegra_api.models.errors.AgentProtocolError` | دالة |
| `ايجرا_ابي_موديلس_يرورس_جلب_خطأ_نوع` | `aegra_api.models.errors.get_error_type` | دالة |
| `ايجرا_ابي_ميدليوار_كونتينت_نوع_فيكس_كونتينت_نوع_فيكس_ميدليوار` | `aegra_api.middleware.content_type_fix.ContentTypeFixMiddleware` | دالة |
| `ايجرا_ابي_ميدليوار_لوجير_ميدليوار_اكسيس_معلومات` | `aegra_api.middleware.logger_middleware.AccessInfo` | دالة |
| `ايجرا_ابي_ميدليوار_لوجير_ميدليوار_ستروكت_سجل_ميدليوار` | `aegra_api.middleware.logger_middleware.StructLogMiddleware` | دالة |
| `ايجرا_ابي_وبسيرفابيليتي_أساس_جلب_تراسينج_كالباكس` | `aegra_api.observability.base.get_tracing_callbacks` | دالة |
| `ايجرا_ابي_وبسيرفابيليتي_أساس_جلب_تراسينج_ميتاداتا` | `aegra_api.observability.base.get_tracing_metadata` | دالة |
| `ايجرا_ابي_وبسيرفابيليتي_أساس_جلب_وبسيرفابيليتي_ماناجير` | `aegra_api.observability.base.get_observability_manager` | دالة |
| `ايجرا_ابي_وبسيرفابيليتي_أساس_وبسيرفابيليتي_بروفيدير` | `aegra_api.observability.base.ObservabilityProvider` | دالة |
| `ايجرا_ابي_وبسيرفابيليتي_أساس_وبسيرفابيليتي_بروفيدير_جلب_كالباكس` | `aegra_api.observability.base.ObservabilityProvider.get_callbacks` | دالة |
| `ايجرا_ابي_وبسيرفابيليتي_أساس_وبسيرفابيليتي_بروفيدير_جلب_ميتاداتا` | `aegra_api.observability.base.ObservabilityProvider.get_metadata` | دالة |
| `ايجرا_ابي_وبسيرفابيليتي_أساس_وبسيرفابيليتي_بروفيدير_هل_ينابليد` | `aegra_api.observability.base.ObservabilityProvider.is_enabled` | دالة |
| `ايجرا_ابي_وبسيرفابيليتي_أساس_وبسيرفابيليتي_ماناجير` | `aegra_api.observability.base.ObservabilityManager` | دالة |
| `ايجرا_ابي_وبسيرفابيليتي_أساس_وبسيرفابيليتي_ماناجير_جلب_كل_كالباكس` | `aegra_api.observability.base.ObservabilityManager.get_all_callbacks` | دالة |
| `ايجرا_ابي_وبسيرفابيليتي_أساس_وبسيرفابيليتي_ماناجير_جلب_كل_ميتاداتا` | `aegra_api.observability.base.ObservabilityManager.get_all_metadata` | دالة |
| `ايجرا_ابي_وبسيرفابيليتي_أساس_وبسيرفابيليتي_ماناجير_ريجيستير_بروفيدير` | `aegra_api.observability.base.ObservabilityManager.register_provider` | دالة |
| `ايجرا_ابي_وتيلس_اسيستانتس_ريسولف_اسيستانت_يد` | `aegra_api.utils.assistants.resolve_assistant_id` | دالة |
| `ايجرا_ابي_وتيلس_س_وتيلس_جينيرات_يفينت_يد` | `aegra_api.utils.sse_utils.generate_event_id` | دالة |
| `ايجرا_ابي_وتيلس_س_وتيلس_يكستراكت_يفينت_تسلسل` | `aegra_api.utils.sse_utils.extract_event_sequence` | دالة |
| `ايجرا_ابي_وتيلس_ستاتوس_كومبات_فاليدات_ثريد_ستاتوس` | `aegra_api.utils.status_compat.validate_thread_status` | دالة |
| `ايجرا_ابي_وتيلس_ستاتوس_كومبات_فاليدات_شغّل_ستاتوس` | `aegra_api.utils.status_compat.validate_run_status` | دالة |
| `ايجرا_ابي_وتيلس_سيتوب_تسجيل_جلب_تسجيل_إعداد` | `aegra_api.utils.setup_logging.get_logging_config` | دالة |
| `ايجرا_ابي_وتيلس_سيتوب_تسجيل_سيتوب_تسجيل` | `aegra_api.utils.setup_logging.setup_logging` | دالة |
| `ايجرا_ابي_سيرفيسيس_يفينت_ستور_يفينت_ستور_كلينوب_ينتيرفال` | `aegra_api.services.event_store.EventStore.CLEANUP_INTERVAL` | ثابت |
