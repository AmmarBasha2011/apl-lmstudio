Last updated: 2026-12-07

# مكتبة lmstudio للغة APL

مكتبة lmstudio للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `lmstudio`.

## التثبيت

```
عمار مكتبة تحميل lmstudio
```

أو من داخل مشروعك:

```apl
استورد lmstudio
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `lmstudio`، فلازم تكون متسطبة:

```
pip install lmstudio
```

## الكلمات اللي بتضيفها

**278 عنصراً عربياً** (الدوال: 273، الثوابت: 5).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `لمستوديو_LM_ستوديو_OS_خطأ` | `lmstudio.LMStudioOSError` | دالة |
| `لمستوديو_LM_ستوديو_بريديكتيون_خطأ` | `lmstudio.LMStudioPredictionError` | دالة |
| `لمستوديو_LM_ستوديو_بريسيت_نوت_فاوند_خطأ` | `lmstudio.LMStudioPresetNotFoundError` | دالة |
| `لمستوديو_LM_ستوديو_تشانيل_كلوسيد_خطأ` | `lmstudio.LMStudioChannelClosedError` | دالة |
| `لمستوديو_LM_ستوديو_خطأ` | `lmstudio.LMStudioError` | دالة |
| `لمستوديو_LM_ستوديو_رونتيم_خطأ` | `lmstudio.LMStudioRuntimeError` | دالة |
| `لمستوديو_LM_ستوديو_سيرفير_خطأ` | `lmstudio.LMStudioServerError` | دالة |
| `لمستوديو_LM_ستوديو_سيرفير_خطأ_فروم_ديتيلس` | `lmstudio.LMStudioServerError.from_details` | دالة |
| `لمستوديو_LM_ستوديو_قيمة_خطأ` | `lmstudio.LMStudioValueError` | دالة |
| `لمستوديو_LM_ستوديو_كانسيليد_خطأ` | `lmstudio.LMStudioCancelledError` | دالة |
| `لمستوديو_LM_ستوديو_كلينت_خطأ` | `lmstudio.LMStudioClientError` | دالة |
| `لمستوديو_LM_ستوديو_مهلة_خطأ` | `lmstudio.LMStudioTimeoutError` | دالة |
| `لمستوديو_LM_ستوديو_موديل_نوت_فاوند_خطأ` | `lmstudio.LMStudioModelNotFoundError` | دالة |
| `لمستوديو_LM_ستوديو_ونكنون_ميساج_وارنينج` | `lmstudio.LMStudioUnknownMessageWarning` | دالة |
| `لمستوديو_LM_ستوديو_ويبسوكيت_خطأ` | `lmstudio.LMStudioWebsocketError` | دالة |
| `لمستوديو_أساس_موديل` | `lmstudio.BaseModel` | دالة |
| `لمستوديو_أساس_موديل_موديل_جسون_ستشيما` | `lmstudio.BaseModel.model_json_schema` | دالة |
| `لمستوديو_اسينك_ابي_اسينك_LLM` | `lmstudio.async_api.AsyncLLM` | دالة |
| `لمستوديو_اسينك_ابي_اسينك_LLM_ابلي_برومبت_تيمبلات` | `lmstudio.async_api.AsyncLLM.apply_prompt_template` | دالة |
| `لمستوديو_اسينك_ابي_اسينك_LLM_اكت` | `lmstudio.async_api.AsyncLLM.act` | دالة |
| `لمستوديو_اسينك_ابي_اسينك_LLM_ريسبوند` | `lmstudio.async_api.AsyncLLM.respond` | دالة |
| `لمستوديو_اسينك_ابي_اسينك_LLM_ريسبوند_تدفق` | `lmstudio.async_api.AsyncLLM.respond_stream` | دالة |
| `لمستوديو_اسينك_ابي_اسينك_LLM_كومبليت` | `lmstudio.async_api.AsyncLLM.complete` | دالة |
| `لمستوديو_اسينك_ابي_اسينك_LLM_كومبليت_تدفق` | `lmstudio.async_api.AsyncLLM.complete_stream` | دالة |
| `لمستوديو_اسينك_ابي_اسينك_افيلابل_موديل` | `lmstudio.async_api.AsyncAvailableModel` | دالة |
| `لمستوديو_اسينك_ابي_اسينك_افيلابل_موديل_جلب_دونلود_خيارات` | `lmstudio.async_api.AsyncAvailableModel.get_download_options` | دالة |
| `لمستوديو_اسينك_ابي_اسينك_بريديكتيون_تدفق` | `lmstudio.async_api.AsyncPredictionStream` | دالة |
| `لمستوديو_اسينك_ابي_اسينك_بريديكتيون_تدفق_اكلوس` | `lmstudio.async_api.AsyncPredictionStream.aclose` | دالة |
| `لمستوديو_اسينك_ابي_اسينك_بريديكتيون_تدفق_انتظار_فور_نتيجة` | `lmstudio.async_api.AsyncPredictionStream.wait_for_result` | دالة |
| `لمستوديو_اسينك_ابي_اسينك_بريديكتيون_تدفق_بدء` | `lmstudio.async_api.AsyncPredictionStream.start` | دالة |
| `لمستوديو_اسينك_ابي_اسينك_بريديكتيون_تدفق_كانسيل` | `lmstudio.async_api.AsyncPredictionStream.cancel` | دالة |
| `لمستوديو_اسينك_ابي_اسينك_تشانيل` | `lmstudio.async_api.AsyncChannel` | دالة |
| `لمستوديو_اسينك_ابي_اسينك_تشانيل_انتظار_فور_نتيجة` | `lmstudio.async_api.AsyncChannel.wait_for_result` | دالة |
| `لمستوديو_اسينك_ابي_اسينك_تشانيل_جلب_كريتيون_ميساج` | `lmstudio.async_api.AsyncChannel.get_creation_message` | دالة |
| `لمستوديو_اسينك_ابي_اسينك_تشانيل_ركس_تدفق` | `lmstudio.async_api.AsyncChannel.rx_stream` | دالة |
| `لمستوديو_اسينك_ابي_اسينك_تشانيل_سيند_ميساج` | `lmstudio.async_api.AsyncChannel.send_message` | دالة |
| `لمستوديو_اسينك_ابي_اسينك_تشانيل_كانسيل` | `lmstudio.async_api.AsyncChannel.cancel` | دالة |
| `لمستوديو_اسينك_ابي_اسينك_دونلوديد_لم` | `lmstudio.async_api.AsyncDownloadedLlm` | دالة |
| `لمستوديو_اسينك_ابي_اسينك_دونلوديد_موديل` | `lmstudio.async_api.AsyncDownloadedModel` | دالة |
| `لمستوديو_اسينك_ابي_اسينك_دونلوديد_موديل_حمّل_جديد_ينستانك` | `lmstudio.async_api.AsyncDownloadedModel.load_new_instance` | دالة |
| `لمستوديو_اسينك_ابي_اسينك_دونلوديد_موديل_موديل` | `lmstudio.async_api.AsyncDownloadedModel.model` | دالة |
| `لمستوديو_اسينك_ابي_اسينك_دونلوديد_يمبيدينج_موديل` | `lmstudio.async_api.AsyncDownloadedEmbeddingModel` | دالة |
| `لمستوديو_اسينك_ابي_اسينك_ريموت_استدعاء` | `lmstudio.async_api.AsyncRemoteCall` | دالة |
| `لمستوديو_اسينك_ابي_اسينك_ريموت_استدعاء_جلب_ربك_ميساج` | `lmstudio.async_api.AsyncRemoteCall.get_rpc_message` | دالة |
| `لمستوديو_اسينك_ابي_اسينك_ريموت_استدعاء_ريسيف_نتيجة` | `lmstudio.async_api.AsyncRemoteCall.receive_result` | دالة |
| `لمستوديو_اسينك_ابي_اسينك_كلينت` | `lmstudio.async_api.AsyncClient` | دالة |
| `لمستوديو_اسينك_ابي_اسينك_كلينت_اكلوس` | `lmstudio.async_api.AsyncClient.aclose` | دالة |
| `لمستوديو_اسينك_ابي_اسينك_كلينت_بريبار_يماج` | `lmstudio.async_api.AsyncClient.prepare_image` | دالة |
| `لمستوديو_اسينك_ابي_اسينك_كلينت_جد_افتراضي_لوكال_ابي_هوست` | `lmstudio.async_api.AsyncClient.find_default_local_api_host` | دالة |
| `لمستوديو_اسينك_ابي_اسينك_كلينت_قائمة_دونلوديد_موديلس` | `lmstudio.async_api.AsyncClient.list_downloaded_models` | دالة |
| `لمستوديو_اسينك_ابي_اسينك_كلينت_قائمة_لوديد_موديلس` | `lmstudio.async_api.AsyncClient.list_loaded_models` | دالة |
| `لمستوديو_اسينك_ابي_اسينك_كلينت_هل_فاليد_ابي_هوست` | `lmstudio.async_api.AsyncClient.is_valid_api_host` | دالة |
| `لمستوديو_اسينك_ابي_اسينك_موديل_دونلود_خيار` | `lmstudio.async_api.AsyncModelDownloadOption` | دالة |
| `لمستوديو_اسينك_ابي_اسينك_موديل_دونلود_خيار_دونلود` | `lmstudio.async_api.AsyncModelDownloadOption.download` | دالة |
| `لمستوديو_اسينك_ابي_اسينك_موديل_هاندل` | `lmstudio.async_api.AsyncModelHandle` | دالة |
| `لمستوديو_اسينك_ابي_اسينك_موديل_هاندل_توكينيز` | `lmstudio.async_api.AsyncModelHandle.tokenize` | دالة |
| `لمستوديو_اسينك_ابي_اسينك_موديل_هاندل_جلب_حمّل_إعداد` | `lmstudio.async_api.AsyncModelHandle.get_load_config` | دالة |
| `لمستوديو_اسينك_ابي_اسينك_موديل_هاندل_جلب_كونتيكست_طول` | `lmstudio.async_api.AsyncModelHandle.get_context_length` | دالة |
| `لمستوديو_اسينك_ابي_اسينك_موديل_هاندل_جلب_معلومات` | `lmstudio.async_api.AsyncModelHandle.get_info` | دالة |
| `لمستوديو_اسينك_ابي_اسينك_موديل_هاندل_عدد_توكينس` | `lmstudio.async_api.AsyncModelHandle.count_tokens` | دالة |
| `لمستوديو_اسينك_ابي_اسينك_موديل_هاندل_ونلود` | `lmstudio.async_api.AsyncModelHandle.unload` | دالة |
| `لمستوديو_اسينك_ابي_اسينك_يمبيدينج_موديل` | `lmstudio.async_api.AsyncEmbeddingModel` | دالة |
| `لمستوديو_اسينك_ابي_اسينك_يمبيدينج_موديل_يمبيد` | `lmstudio.async_api.AsyncEmbeddingModel.embed` | دالة |
| `لمستوديو_بلوجين_LM_ستوديو_بلوجين_رونتيم_خطأ` | `lmstudio.plugin.LMStudioPluginRuntimeError` | دالة |
| `لمستوديو_بلوجين_LM_ستوديو_بلوجين_ينيت_خطأ` | `lmstudio.plugin.LMStudioPluginInitError` | دالة |
| `لمستوديو_بلوجين_أساس_إعداد_ستشيما` | `lmstudio.plugin.BaseConfigSchema` | دالة |
| `لمستوديو_بلوجين_إعداد_ستشيماس_إعداد_فيلد` | `lmstudio.plugin.config_schemas.config_field` | دالة |
| `لمستوديو_بلوجين_رونير_بلوجين_كلينت` | `lmstudio.plugin.runner.PluginClient` | دالة |
| `لمستوديو_بلوجين_رونير_بلوجين_كلينت_شغّل_بلوجين` | `lmstudio.plugin.runner.PluginClient.run_plugin` | دالة |
| `لمستوديو_بلوجين_رونير_جلب_بلوجين_كريدينتيالس_فروم_ينف` | `lmstudio.plugin.runner.get_plugin_credentials_from_env` | دالة |
| `لمستوديو_بلوجين_رونير_شغّل_بلوجين` | `lmstudio.plugin.runner.run_plugin` | دالة |
| `لمستوديو_بلوجين_رونير_شغّل_بلوجين_اسينك` | `lmstudio.plugin.runner.run_plugin_async` | دالة |
| `لمستوديو_بلوجين_سدك_ابي_بلوجين_سدك_نوع` | `lmstudio.plugin.sdk_api.plugin_sdk_type` | دالة |
| `لمستوديو_بلوجين_كلي_مين` | `lmstudio.plugin.cli.main` | دالة |
| `لمستوديو_بلوجين_هوكس_برومبت_بريبروسيسور_برومبت_بريبروسيسور` | `lmstudio.plugin.hooks.prompt_preprocessor.PromptPreprocessor` | دالة |
| `لمستوديو_بلوجين_هوكس_برومبت_بريبروسيسور_برومبت_بريبروسيسور_بروسيس_ريكويستس` | `lmstudio.plugin.hooks.prompt_preprocessor.PromptPreprocessor.process_requests` | دالة |
| `لمستوديو_بلوجين_هوكس_برومبت_بريبروسيسور_برومبت_بريبروسيسور_كونترولير` | `lmstudio.plugin.hooks.prompt_preprocessor.PromptPreprocessorController` | دالة |
| `لمستوديو_بلوجين_هوكس_برومبت_بريبروسيسور_برومبت_بريبروسيسور_كونترولير_نوتيفي_بدء` | `lmstudio.plugin.hooks.prompt_preprocessor.PromptPreprocessorController.notify_start` | دالة |
| `لمستوديو_بلوجين_هوكس_برومبت_بريبروسيسور_برومبت_بريبروسيسور_كونترولير_نوتيفي_دون` | `lmstudio.plugin.hooks.prompt_preprocessor.PromptPreprocessorController.notify_done` | دالة |
| `لمستوديو_بلوجين_هوكس_برومبت_بريبروسيسور_برومبت_بريبروسيسينج_ابورت_يفينت` | `lmstudio.plugin.hooks.prompt_preprocessor.PromptPreprocessingAbortEvent` | دالة |
| `لمستوديو_بلوجين_هوكس_برومبت_بريبروسيسور_برومبت_بريبروسيسينج_ريكويست_يفينت` | `lmstudio.plugin.hooks.prompt_preprocessor.PromptPreprocessingRequestEvent` | دالة |
| `لمستوديو_بلوجين_هوكس_برومبت_بريبروسيسور_برومبت_بريبروسيسينج_يندبوينت` | `lmstudio.plugin.hooks.prompt_preprocessor.PromptPreprocessingEndpoint` | دالة |
| `لمستوديو_بلوجين_هوكس_برومبت_بريبروسيسور_برومبت_بريبروسيسينج_يندبوينت_تكرار_ميساج_يفينتس` | `lmstudio.plugin.hooks.prompt_preprocessor.PromptPreprocessingEndpoint.iter_message_events` | دالة |
| `لمستوديو_بلوجين_هوكس_برومبت_بريبروسيسور_برومبت_بريبروسيسينج_يندبوينت_هاندل_ركس_يفينت` | `lmstudio.plugin.hooks.prompt_preprocessor.PromptPreprocessingEndpoint.handle_rx_event` | دالة |
| `لمستوديو_بلوجين_هوكس_برومبت_بريبروسيسور_شغّل_برومبت_بريبروسيسور` | `lmstudio.plugin.hooks.prompt_preprocessor.run_prompt_preprocessor` | دالة |
| `لمستوديو_بلوجين_هوكس_توكين_جينيراتور_توكين_جينيراتور_كونترولير` | `lmstudio.plugin.hooks.token_generator.TokenGeneratorController` | دالة |
| `لمستوديو_بلوجين_هوكس_توكين_جينيراتور_شغّل_توكين_جينيراتور` | `lmstudio.plugin.hooks.token_generator.run_token_generator` | دالة |
| `لمستوديو_بلوجين_هوكس_تولس_بروفيدير_اسينك_تول_استدعاء_كونتيكست` | `lmstudio.plugin.hooks.tools_provider.AsyncToolCallContext` | دالة |
| `لمستوديو_بلوجين_هوكس_تولس_بروفيدير_اسينك_تول_استدعاء_كونتيكست_نوتيفي_ستاتوس` | `lmstudio.plugin.hooks.tools_provider.AsyncToolCallContext.notify_status` | دالة |
| `لمستوديو_بلوجين_هوكس_تولس_بروفيدير_اسينك_تول_استدعاء_كونتيكست_نوتيفي_وارنينج` | `lmstudio.plugin.hooks.tools_provider.AsyncToolCallContext.notify_warning` | دالة |
| `لمستوديو_بلوجين_هوكس_تولس_بروفيدير_بروفيد_تولس_ابورت_استدعاء_يفينت` | `lmstudio.plugin.hooks.tools_provider.ProvideToolsAbortCallEvent` | دالة |
| `لمستوديو_بلوجين_هوكس_تولس_بروفيدير_بروفيد_تولس_استدعاء_تول_يفينت` | `lmstudio.plugin.hooks.tools_provider.ProvideToolsCallToolEvent` | دالة |
| `لمستوديو_بلوجين_هوكس_تولس_بروفيدير_بروفيد_تولس_تجاهل_سيسيون_يفينت` | `lmstudio.plugin.hooks.tools_provider.ProvideToolsDiscardSessionEvent` | دالة |
| `لمستوديو_بلوجين_هوكس_تولس_بروفيدير_بروفيد_تولس_ينيت_سيسيون_يفينت` | `lmstudio.plugin.hooks.tools_provider.ProvideToolsInitSessionEvent` | دالة |
| `لمستوديو_بلوجين_هوكس_تولس_بروفيدير_تول_استدعاء_كونتيكست` | `lmstudio.plugin.hooks.tools_provider.ToolCallContext` | دالة |
| `لمستوديو_بلوجين_هوكس_تولس_بروفيدير_تول_استدعاء_كونتيكست_نوتيفي_ستاتوس` | `lmstudio.plugin.hooks.tools_provider.ToolCallContext.notify_status` | دالة |
| `لمستوديو_بلوجين_هوكس_تولس_بروفيدير_تول_استدعاء_كونتيكست_نوتيفي_وارنينج` | `lmstudio.plugin.hooks.tools_provider.ToolCallContext.notify_warning` | دالة |
| `لمستوديو_بلوجين_هوكس_تولس_بروفيدير_تول_استدعاء_هاندلير` | `lmstudio.plugin.hooks.tools_provider.ToolCallHandler` | دالة |
| `لمستوديو_بلوجين_هوكس_تولس_بروفيدير_تول_استدعاء_هاندلير_ابورت_تول_استدعاء` | `lmstudio.plugin.hooks.tools_provider.ToolCallHandler.abort_tool_call` | دالة |
| `لمستوديو_بلوجين_هوكس_تولس_بروفيدير_تول_استدعاء_هاندلير_بدء_تول_استدعاء` | `lmstudio.plugin.hooks.tools_provider.ToolCallHandler.start_tool_call` | دالة |
| `لمستوديو_بلوجين_هوكس_تولس_بروفيدير_تول_استدعاء_هاندلير_تجاهل_سيسيون` | `lmstudio.plugin.hooks.tools_provider.ToolCallHandler.discard_session` | دالة |
| `لمستوديو_بلوجين_هوكس_تولس_بروفيدير_تول_استدعاء_هاندلير_ريسيف_تول_كالس` | `lmstudio.plugin.hooks.tools_provider.ToolCallHandler.receive_tool_calls` | دالة |
| `لمستوديو_بلوجين_هوكس_تولس_بروفيدير_تولس_بروفيدير` | `lmstudio.plugin.hooks.tools_provider.ToolsProvider` | دالة |
| `لمستوديو_بلوجين_هوكس_تولس_بروفيدير_تولس_بروفيدير_بروسيس_ريكويستس` | `lmstudio.plugin.hooks.tools_provider.ToolsProvider.process_requests` | دالة |
| `لمستوديو_بلوجين_هوكس_تولس_بروفيدير_تولس_بروفيدير_كونترولير` | `lmstudio.plugin.hooks.tools_provider.ToolsProviderController` | دالة |
| `لمستوديو_بلوجين_هوكس_تولس_بروفيدير_تولس_بروفيدير_يندبوينت` | `lmstudio.plugin.hooks.tools_provider.ToolsProviderEndpoint` | دالة |
| `لمستوديو_بلوجين_هوكس_تولس_بروفيدير_تولس_بروفيدير_يندبوينت_تكرار_ميساج_يفينتس` | `lmstudio.plugin.hooks.tools_provider.ToolsProviderEndpoint.iter_message_events` | دالة |
| `لمستوديو_بلوجين_هوكس_تولس_بروفيدير_تولس_بروفيدير_يندبوينت_هاندل_ركس_يفينت` | `lmstudio.plugin.hooks.tools_provider.ToolsProviderEndpoint.handle_rx_event` | دالة |
| `لمستوديو_بلوجين_هوكس_تولس_بروفيدير_جلب_تول_استدعاء_كونتيكست` | `lmstudio.plugin.hooks.tools_provider.get_tool_call_context` | دالة |
| `لمستوديو_بلوجين_هوكس_تولس_بروفيدير_جلب_تول_استدعاء_كونتيكست_اسينك` | `lmstudio.plugin.hooks.tools_provider.get_tool_call_context_async` | دالة |
| `لمستوديو_بلوجين_هوكس_تولس_بروفيدير_شغّل_تولس_بروفيدير` | `lmstudio.plugin.hooks.tools_provider.run_tools_provider` | دالة |
| `لمستوديو_بلوجين_هوكس_كومون_ستاتوس_بلوك_كونترولير` | `lmstudio.plugin.hooks.common.StatusBlockController` | دالة |
| `لمستوديو_بلوجين_هوكس_كومون_ستاتوس_بلوك_كونترولير_نوتيفي_ابورتيد` | `lmstudio.plugin.hooks.common.StatusBlockController.notify_aborted` | دالة |
| `لمستوديو_بلوجين_هوكس_كومون_ستاتوس_بلوك_كونترولير_نوتيفي_خطأ` | `lmstudio.plugin.hooks.common.StatusBlockController.notify_error` | دالة |
| `لمستوديو_بلوجين_هوكس_كومون_ستاتوس_بلوك_كونترولير_نوتيفي_دون` | `lmstudio.plugin.hooks.common.StatusBlockController.notify_done` | دالة |
| `لمستوديو_بلوجين_هوكس_كومون_ستاتوس_بلوك_كونترولير_نوتيفي_كانسيليد` | `lmstudio.plugin.hooks.common.StatusBlockController.notify_canceled` | دالة |
| `لمستوديو_بلوجين_هوكس_كومون_ستاتوس_بلوك_كونترولير_نوتيفي_وركينج` | `lmstudio.plugin.hooks.common.StatusBlockController.notify_working` | دالة |
| `لمستوديو_بلوجين_هوكس_كومون_ستاتوس_بلوك_كونترولير_نوتيفي_ويتينج` | `lmstudio.plugin.hooks.common.StatusBlockController.notify_waiting` | دالة |
| `لمستوديو_بلوجين_هوكس_كومون_سيرفير_ريكويست_خطأ` | `lmstudio.plugin.hooks.common.ServerRequestError` | دالة |
| `لمستوديو_بلوجين_هوكس_كومون_هوك_كونترولير` | `lmstudio.plugin.hooks.common.HookController` | دالة |
| `لمستوديو_تزامن_ابي_LLM` | `lmstudio.sync_api.LLM` | دالة |
| `لمستوديو_تزامن_ابي_LLM_ابلي_برومبت_تيمبلات` | `lmstudio.sync_api.LLM.apply_prompt_template` | دالة |
| `لمستوديو_تزامن_ابي_LLM_اكت` | `lmstudio.sync_api.LLM.act` | دالة |
| `لمستوديو_تزامن_ابي_LLM_ريسبوند` | `lmstudio.sync_api.LLM.respond` | دالة |
| `لمستوديو_تزامن_ابي_LLM_ريسبوند_تدفق` | `lmstudio.sync_api.LLM.respond_stream` | دالة |
| `لمستوديو_تزامن_ابي_LLM_كومبليت` | `lmstudio.sync_api.LLM.complete` | دالة |
| `لمستوديو_تزامن_ابي_LLM_كومبليت_تدفق` | `lmstudio.sync_api.LLM.complete_stream` | دالة |
| `لمستوديو_تزامن_ابي_افيلابل_موديل` | `lmstudio.sync_api.AvailableModel` | دالة |
| `لمستوديو_تزامن_ابي_افيلابل_موديل_جلب_دونلود_خيارات` | `lmstudio.sync_api.AvailableModel.get_download_options` | دالة |
| `لمستوديو_تزامن_ابي_بريبار_يماج` | `lmstudio.sync_api.prepare_image` | دالة |
| `لمستوديو_تزامن_ابي_بريديكتيون_تدفق` | `lmstudio.sync_api.PredictionStream` | دالة |
| `لمستوديو_تزامن_ابي_بريديكتيون_تدفق_أغلق` | `lmstudio.sync_api.PredictionStream.close` | دالة |
| `لمستوديو_تزامن_ابي_بريديكتيون_تدفق_انتظار_فور_نتيجة` | `lmstudio.sync_api.PredictionStream.wait_for_result` | دالة |
| `لمستوديو_تزامن_ابي_بريديكتيون_تدفق_بدء` | `lmstudio.sync_api.PredictionStream.start` | دالة |
| `لمستوديو_تزامن_ابي_بريديكتيون_تدفق_كانسيل` | `lmstudio.sync_api.PredictionStream.cancel` | دالة |
| `لمستوديو_تزامن_ابي_تزامن_LM_ستوديو_ويبسوكيت` | `lmstudio.sync_api.SyncLMStudioWebsocket` | دالة |
| `لمستوديو_تزامن_ابي_تزامن_LM_ستوديو_ويبسوكيت_أغلق` | `lmstudio.sync_api.SyncLMStudioWebsocket.close` | دالة |
| `لمستوديو_تزامن_ابي_تزامن_LM_ستوديو_ويبسوكيت_افتح_تشانيل` | `lmstudio.sync_api.SyncLMStudioWebsocket.open_channel` | دالة |
| `لمستوديو_تزامن_ابي_تزامن_LM_ستوديو_ويبسوكيت_ديسكونيكت` | `lmstudio.sync_api.SyncLMStudioWebsocket.disconnect` | دالة |
| `لمستوديو_تزامن_ابي_تزامن_LM_ستوديو_ويبسوكيت_ريموت_استدعاء` | `lmstudio.sync_api.SyncLMStudioWebsocket.remote_call` | دالة |
| `لمستوديو_تزامن_ابي_تزامن_LM_ستوديو_ويبسوكيت_كونيكت` | `lmstudio.sync_api.SyncLMStudioWebsocket.connect` | دالة |
| `لمستوديو_تزامن_ابي_تزامن_تشانيل` | `lmstudio.sync_api.SyncChannel` | دالة |
| `لمستوديو_تزامن_ابي_تزامن_تشانيل_انتظار_فور_نتيجة` | `lmstudio.sync_api.SyncChannel.wait_for_result` | دالة |
| `لمستوديو_تزامن_ابي_تزامن_تشانيل_جلب_كريتيون_ميساج` | `lmstudio.sync_api.SyncChannel.get_creation_message` | دالة |
| `لمستوديو_تزامن_ابي_تزامن_تشانيل_ركس_تدفق` | `lmstudio.sync_api.SyncChannel.rx_stream` | دالة |
| `لمستوديو_تزامن_ابي_تزامن_تشانيل_سيند_ميساج` | `lmstudio.sync_api.SyncChannel.send_message` | دالة |
| `لمستوديو_تزامن_ابي_تزامن_تشانيل_كانسيل` | `lmstudio.sync_api.SyncChannel.cancel` | دالة |
| `لمستوديو_تزامن_ابي_تزامن_ريموت_استدعاء` | `lmstudio.sync_api.SyncRemoteCall` | دالة |
| `لمستوديو_تزامن_ابي_تزامن_ريموت_استدعاء_جلب_ربك_ميساج` | `lmstudio.sync_api.SyncRemoteCall.get_rpc_message` | دالة |
| `لمستوديو_تزامن_ابي_تزامن_ريموت_استدعاء_ريسيف_نتيجة` | `lmstudio.sync_api.SyncRemoteCall.receive_result` | دالة |
| `لمستوديو_تزامن_ابي_تزامن_موديل_هاندل` | `lmstudio.sync_api.SyncModelHandle` | دالة |
| `لمستوديو_تزامن_ابي_تزامن_موديل_هاندل_توكينيز` | `lmstudio.sync_api.SyncModelHandle.tokenize` | دالة |
| `لمستوديو_تزامن_ابي_تزامن_موديل_هاندل_جلب_حمّل_إعداد` | `lmstudio.sync_api.SyncModelHandle.get_load_config` | دالة |
| `لمستوديو_تزامن_ابي_تزامن_موديل_هاندل_جلب_كونتيكست_طول` | `lmstudio.sync_api.SyncModelHandle.get_context_length` | دالة |
| `لمستوديو_تزامن_ابي_تزامن_موديل_هاندل_جلب_معلومات` | `lmstudio.sync_api.SyncModelHandle.get_info` | دالة |
| `لمستوديو_تزامن_ابي_تزامن_موديل_هاندل_عدد_توكينس` | `lmstudio.sync_api.SyncModelHandle.count_tokens` | دالة |
| `لمستوديو_تزامن_ابي_تزامن_موديل_هاندل_ونلود` | `lmstudio.sync_api.SyncModelHandle.unload` | دالة |
| `لمستوديو_تزامن_ابي_جلب_افتراضي_كلينت` | `lmstudio.sync_api.get_default_client` | دالة |
| `لمستوديو_تزامن_ابي_جلب_تزامن_ابي_مهلة` | `lmstudio.sync_api.get_sync_api_timeout` | دالة |
| `لمستوديو_تزامن_ابي_دونلوديد_لم` | `lmstudio.sync_api.DownloadedLlm` | دالة |
| `لمستوديو_تزامن_ابي_دونلوديد_موديل` | `lmstudio.sync_api.DownloadedModel` | دالة |
| `لمستوديو_تزامن_ابي_دونلوديد_موديل_حمّل_جديد_ينستانك` | `lmstudio.sync_api.DownloadedModel.load_new_instance` | دالة |
| `لمستوديو_تزامن_ابي_دونلوديد_موديل_موديل` | `lmstudio.sync_api.DownloadedModel.model` | دالة |
| `لمستوديو_تزامن_ابي_دونلوديد_يمبيدينج_موديل` | `lmstudio.sync_api.DownloadedEmbeddingModel` | دالة |
| `لمستوديو_تزامن_ابي_ضبط_تزامن_ابي_مهلة` | `lmstudio.sync_api.set_sync_api_timeout` | دالة |
| `لمستوديو_تزامن_ابي_قائمة_دونلوديد_موديلس` | `lmstudio.sync_api.list_downloaded_models` | دالة |
| `لمستوديو_تزامن_ابي_قائمة_لوديد_موديلس` | `lmstudio.sync_api.list_loaded_models` | دالة |
| `لمستوديو_تزامن_ابي_كلينت` | `lmstudio.sync_api.Client` | دالة |
| `لمستوديو_تزامن_ابي_كلينت_أغلق` | `lmstudio.sync_api.Client.close` | دالة |
| `لمستوديو_تزامن_ابي_كلينت_بريبار_يماج` | `lmstudio.sync_api.Client.prepare_image` | دالة |
| `لمستوديو_تزامن_ابي_كلينت_جد_افتراضي_لوكال_ابي_هوست` | `lmstudio.sync_api.Client.find_default_local_api_host` | دالة |
| `لمستوديو_تزامن_ابي_كلينت_قائمة_دونلوديد_موديلس` | `lmstudio.sync_api.Client.list_downloaded_models` | دالة |
| `لمستوديو_تزامن_ابي_كلينت_قائمة_لوديد_موديلس` | `lmstudio.sync_api.Client.list_loaded_models` | دالة |
| `لمستوديو_تزامن_ابي_كلينت_هل_فاليد_ابي_هوست` | `lmstudio.sync_api.Client.is_valid_api_host` | دالة |
| `لمستوديو_تزامن_ابي_كونفيجور_افتراضي_كلينت` | `lmstudio.sync_api.configure_default_client` | دالة |
| `لمستوديو_تزامن_ابي_لم` | `lmstudio.sync_api.llm` | دالة |
| `لمستوديو_تزامن_ابي_موديل_دونلود_خيار` | `lmstudio.sync_api.ModelDownloadOption` | دالة |
| `لمستوديو_تزامن_ابي_موديل_دونلود_خيار_دونلود` | `lmstudio.sync_api.ModelDownloadOption.download` | دالة |
| `لمستوديو_تزامن_ابي_يمبيدينج_موديل` | `lmstudio.sync_api.EmbeddingModel` | دالة |
| `لمستوديو_تزامن_ابي_يمبيدينج_موديل_2` | `lmstudio.sync_api.embedding_model` | دالة |
| `لمستوديو_تزامن_ابي_يمبيدينج_موديل_يمبيد` | `lmstudio.sync_api.EmbeddingModel.embed` | دالة |
| `لمستوديو_جسون_ابي_LM_ستوديو_ويبسوكيت` | `lmstudio.json_api.LMStudioWebsocket` | دالة |
| `لمستوديو_جسون_ابي_افيلابل_موديل_أساس` | `lmstudio.json_api.AvailableModelBase` | دالة |
| `لمستوديو_جسون_ابي_اكت_نتيجة` | `lmstudio.json_api.ActResult` | دالة |
| `لمستوديو_جسون_ابي_بريديكتيون_بريب_بروجريس_يفينت` | `lmstudio.json_api.PredictionPrepProgressEvent` | دالة |
| `لمستوديو_جسون_ابي_بريديكتيون_تدفق_أساس` | `lmstudio.json_api.PredictionStreamBase` | دالة |
| `لمستوديو_جسون_ابي_بريديكتيون_تدفق_أساس_نتيجة` | `lmstudio.json_api.PredictionStreamBase.result` | دالة |
| `لمستوديو_جسون_ابي_بريديكتيون_تول_استدعاء_ابورتيد_يفينت` | `lmstudio.json_api.PredictionToolCallAbortedEvent` | دالة |
| `لمستوديو_جسون_ابي_بريديكتيون_تول_استدعاء_يفينت` | `lmstudio.json_api.PredictionToolCallEvent` | دالة |
| `لمستوديو_جسون_ابي_بريديكتيون_راوند_نتيجة` | `lmstudio.json_api.PredictionRoundResult` | دالة |
| `لمستوديو_جسون_ابي_بريديكتيون_راوند_نتيجة_فروم_نتيجة` | `lmstudio.json_api.PredictionRoundResult.from_result` | دالة |
| `لمستوديو_جسون_ابي_بريديكتيون_فراجمينت_يفينت` | `lmstudio.json_api.PredictionFragmentEvent` | دالة |
| `لمستوديو_جسون_ابي_بريديكتيون_نتيجة` | `lmstudio.json_api.PredictionResult` | دالة |
| `لمستوديو_جسون_ابي_بريديكتيون_يندبوينت` | `lmstudio.json_api.PredictionEndpoint` | دالة |
| `لمستوديو_جسون_ابي_بريديكتيون_يندبوينت_تكرار_ميساج_يفينتس` | `lmstudio.json_api.PredictionEndpoint.iter_message_events` | دالة |
| `لمستوديو_جسون_ابي_بريديكتيون_يندبوينت_ريكويست_تول_استدعاء` | `lmstudio.json_api.PredictionEndpoint.request_tool_call` | دالة |
| `لمستوديو_جسون_ابي_بريديكتيون_يندبوينت_ريكويست_تول_استدعاء_اسينك` | `lmstudio.json_api.PredictionEndpoint.request_tool_call_async` | دالة |
| `لمستوديو_جسون_ابي_بريديكتيون_يندبوينت_مارك_كانسيليد` | `lmstudio.json_api.PredictionEndpoint.mark_cancelled` | دالة |
| `لمستوديو_جسون_ابي_بريديكتيون_يندبوينت_هاندل_ركس_يفينت` | `lmstudio.json_api.PredictionEndpoint.handle_rx_event` | دالة |
| `لمستوديو_جسون_ابي_تشات_ريسبونس_يندبوينت` | `lmstudio.json_api.ChatResponseEndpoint` | دالة |
| `لمستوديو_جسون_ابي_تشات_ريسبونس_يندبوينت_بارس_تولس` | `lmstudio.json_api.ChatResponseEndpoint.parse_tools` | دالة |
| `لمستوديو_جسون_ابي_تشانيل_ركس_يفينت` | `lmstudio.json_api.ChannelRxEvent` | دالة |
| `لمستوديو_جسون_ابي_تشانيل_فينيشيد_يفينت` | `lmstudio.json_api.ChannelFinishedEvent` | دالة |
| `لمستوديو_جسون_ابي_تشانيل_هاندلير` | `lmstudio.json_api.ChannelHandler` | دالة |
| `لمستوديو_جسون_ابي_تشانيل_هاندلير_جلب_كانسيل_ميساج` | `lmstudio.json_api.ChannelHandler.get_cancel_message` | دالة |
| `لمستوديو_جسون_ابي_تشانيل_هاندلير_جلب_كريتيون_ميساج` | `lmstudio.json_api.ChannelHandler.get_creation_message` | دالة |
| `لمستوديو_جسون_ابي_تشانيل_هاندلير_هاندل_ركس_ميساج` | `lmstudio.json_api.ChannelHandler.handle_rx_message` | دالة |
| `لمستوديو_جسون_ابي_تشانيل_هاندلير_وراب_ميساج` | `lmstudio.json_api.ChannelHandler.wrap_message` | دالة |
| `لمستوديو_جسون_ابي_تشانيل_يندبوينت` | `lmstudio.json_api.ChannelEndpoint` | دالة |
| `لمستوديو_جسون_ابي_تشانيل_يندبوينت_تكرار_ميساج_يفينتس` | `lmstudio.json_api.ChannelEndpoint.iter_message_events` | دالة |
| `لمستوديو_جسون_ابي_تشانيل_يندبوينت_ريبورت_ونكنون_ميساج` | `lmstudio.json_api.ChannelEndpoint.report_unknown_message` | دالة |
| `لمستوديو_جسون_ابي_تشانيل_يندبوينت_نتيجة` | `lmstudio.json_api.ChannelEndpoint.result` | دالة |
| `لمستوديو_جسون_ابي_تشانيل_يندبوينت_هاندل_ركس_يفينت` | `lmstudio.json_api.ChannelEndpoint.handle_rx_event` | دالة |
| `لمستوديو_جسون_ابي_تشانيل_يندبوينت_هاندل_ميساج_يفينتس` | `lmstudio.json_api.ChannelEndpoint.handle_message_events` | دالة |
| `لمستوديو_جسون_ابي_تشيك_موديل_ناميسباك` | `lmstudio.json_api.check_model_namespace` | دالة |
| `لمستوديو_جسون_ابي_تول_بارام_ديف_قاموس` | `lmstudio.json_api.ToolParamDefDict` | دالة |
| `لمستوديو_جسون_ابي_تول_فونكتيون_ديف` | `lmstudio.json_api.ToolFunctionDef` | دالة |
| `لمستوديو_جسون_ابي_تول_فونكتيون_ديف_فروم_كالابل` | `lmstudio.json_api.ToolFunctionDef.from_callable` | دالة |
| `لمستوديو_جسون_ابي_تول_فونكتيون_ديف_قاموس` | `lmstudio.json_api.ToolFunctionDefDict` | دالة |
| `لمستوديو_جسون_ابي_جلب_ور_حمّل_يندبوينت` | `lmstudio.json_api.GetOrLoadEndpoint` | دالة |
| `لمستوديو_جسون_ابي_حمّل_ستروكت` | `lmstudio.json_api.load_struct` | دالة |
| `لمستوديو_جسون_ابي_حمّل_موديل_يندبوينت` | `lmstudio.json_api.LoadModelEndpoint` | دالة |
| `لمستوديو_جسون_ابي_دونلوديد_موديل_أساس` | `lmstudio.json_api.DownloadedModelBase` | دالة |
| `لمستوديو_جسون_ابي_ريموت_استدعاء_هاندلير` | `lmstudio.json_api.RemoteCallHandler` | دالة |
| `لمستوديو_جسون_ابي_ريموت_استدعاء_هاندلير_جلب_ربك_ميساج` | `lmstudio.json_api.RemoteCallHandler.get_rpc_message` | دالة |
| `لمستوديو_جسون_ابي_ريموت_استدعاء_هاندلير_هاندل_ركس_ميساج` | `lmstudio.json_api.RemoteCallHandler.handle_rx_message` | دالة |
| `لمستوديو_جسون_ابي_سيسيون_بيانات` | `lmstudio.json_api.SessionData` | دالة |
| `لمستوديو_جسون_ابي_كلينت_أساس` | `lmstudio.json_api.ClientBase` | دالة |
| `لمستوديو_جسون_ابي_كلينت_سيسيون` | `lmstudio.json_api.ClientSession` | دالة |
| `لمستوديو_جسون_ابي_كومبليتيون_يندبوينت` | `lmstudio.json_api.CompletionEndpoint` | دالة |
| `لمستوديو_جسون_ابي_موديل_أنواع_لم` | `lmstudio.json_api.ModelTypesLlm` | دالة |
| `لمستوديو_جسون_ابي_موديل_أنواع_يمبيدينج` | `lmstudio.json_api.ModelTypesEmbedding` | دالة |
| `لمستوديو_جسون_ابي_موديل_حمّل_نتيجة` | `lmstudio.json_api.ModelLoadResult` | دالة |
| `لمستوديو_جسون_ابي_موديل_دونلود_بروجريس_يفينت` | `lmstudio.json_api.ModelDownloadProgressEvent` | دالة |
| `لمستوديو_جسون_ابي_موديل_دونلود_خيار_أساس` | `lmstudio.json_api.ModelDownloadOptionBase` | دالة |
| `لمستوديو_جسون_ابي_موديل_دونلود_فيناليز_يفينت` | `lmstudio.json_api.ModelDownloadFinalizeEvent` | دالة |
| `لمستوديو_جسون_ابي_موديل_دونلود_يندبوينت` | `lmstudio.json_api.ModelDownloadEndpoint` | دالة |
| `لمستوديو_جسون_ابي_موديل_دونلود_يندبوينت_تكرار_ميساج_يفينتس` | `lmstudio.json_api.ModelDownloadEndpoint.iter_message_events` | دالة |
| `لمستوديو_جسون_ابي_موديل_دونلود_يندبوينت_هاندل_ركس_يفينت` | `lmstudio.json_api.ModelDownloadEndpoint.handle_rx_event` | دالة |
| `لمستوديو_جسون_ابي_موديل_سيسيون_أنواع` | `lmstudio.json_api.ModelSessionTypes` | دالة |
| `لمستوديو_جسون_ابي_موديل_لودينج_بروجريس_يفينت` | `lmstudio.json_api.ModelLoadingProgressEvent` | دالة |
| `لمستوديو_جسون_ابي_موديل_هاندل_أساس` | `lmstudio.json_api.ModelHandleBase` | دالة |
| `لمستوديو_جسون_ابي_مولتيبليكسينج_ماناجير` | `lmstudio.json_api.MultiplexingManager` | دالة |
| `لمستوديو_جسون_ابي_مولتيبليكسينج_ماناجير_اسيجن_استدعاء_يد` | `lmstudio.json_api.MultiplexingManager.assign_call_id` | دالة |
| `لمستوديو_جسون_ابي_مولتيبليكسينج_ماناجير_اسيجن_تشانيل_يد` | `lmstudio.json_api.MultiplexingManager.assign_channel_id` | دالة |
| `لمستوديو_جسون_ابي_مولتيبليكسينج_ماناجير_اكوير_استدعاء_يد` | `lmstudio.json_api.MultiplexingManager.acquire_call_id` | دالة |
| `لمستوديو_جسون_ابي_مولتيبليكسينج_ماناجير_اكوير_تشانيل_يد` | `lmstudio.json_api.MultiplexingManager.acquire_channel_id` | دالة |
| `لمستوديو_جسون_ابي_مولتيبليكسينج_ماناجير_ريليس_استدعاء_يد` | `lmstudio.json_api.MultiplexingManager.release_call_id` | دالة |
| `لمستوديو_جسون_ابي_مولتيبليكسينج_ماناجير_ريليس_تشانيل_يد` | `lmstudio.json_api.MultiplexingManager.release_channel_id` | دالة |
| `لمستوديو_جسون_ابي_مولتيبليكسينج_ماناجير_طبّق_تكس_ميساج` | `lmstudio.json_api.MultiplexingManager.map_tx_message` | دالة |
| `لمستوديو_جسون_ابي_مولتيبليكسينج_ماناجير_طبّق_ركس_ميساج` | `lmstudio.json_api.MultiplexingManager.map_rx_message` | دالة |
| `لمستوديو_جسون_ابي_مولتيبليكسينج_ماناجير_كل_كويويس` | `lmstudio.json_api.MultiplexingManager.all_queues` | دالة |
| `لمستوديو_ستشيماس_LM_ستوديو_ستروكت` | `lmstudio.schemas.LMStudioStruct` | دالة |
| `لمستوديو_ستشيماس_LM_ستوديو_ستروكت_إلى_قاموس` | `lmstudio.schemas.LMStudioStruct.to_dict` | دالة |
| `لمستوديو_ستشيماس_LM_ستوديو_ستروكت_فروم_قاموس` | `lmstudio.schemas.LMStudioStruct.from_dict` | دالة |
| `لمستوديو_ستشيماس_يمبتي_ستروكت` | `lmstudio.schemas.EmptyStruct` | دالة |
| `لمستوديو_ستشيماس_يمبتي_قاموس` | `lmstudio.schemas.EmptyDict` | دالة |
| `لمستوديو_سدك_ابي_سدك_بوبليك_ابي` | `lmstudio.sdk_api.sdk_public_api` | دالة |
| `لمستوديو_سدك_ابي_سدك_بوبليك_ابي_اسينك` | `lmstudio.sdk_api.sdk_public_api_async` | دالة |
| `لمستوديو_سدك_ابي_سدك_بوبليك_نوع` | `lmstudio.sdk_api.sdk_public_type` | دالة |
| `لمستوديو_سدك_ابي_سدك_رد_نداء_ينفوكاتيون` | `lmstudio.sdk_api.sdk_callback_invocation` | دالة |
| `لمستوديو_موديل_ستشيما` | `lmstudio.ModelSchema` | دالة |
| `لمستوديو_موديل_ستشيما_موديل_جسون_ستشيما` | `lmstudio.ModelSchema.model_json_schema` | دالة |
| `لمستوديو_هيستوري_تشات` | `lmstudio.history.Chat` | دالة |
| `لمستوديو_هيستوري_تشات_أضف_اسيستانت_ريسبونس` | `lmstudio.history.Chat.add_assistant_response` | دالة |
| `لمستوديو_هيستوري_تشات_أضف_تول_ريسولتس` | `lmstudio.history.Chat.add_tool_results` | دالة |
| `لمستوديو_هيستوري_تشات_أضف_تول_نتيجة` | `lmstudio.history.Chat.add_tool_result` | دالة |
| `لمستوديو_هيستوري_تشات_أضف_سيستيم_برومبت` | `lmstudio.history.Chat.add_system_prompt` | دالة |
| `لمستوديو_هيستوري_تشات_أضف_وسير_ميساج` | `lmstudio.history.Chat.add_user_message` | دالة |
| `لمستوديو_هيستوري_تشات_أضف_ينتري` | `lmstudio.history.Chat.add_entry` | دالة |
| `لمستوديو_هيستوري_تشات_ألحق` | `lmstudio.history.Chat.append` | دالة |
| `لمستوديو_هيستوري_تشات_انسخ` | `lmstudio.history.Chat.copy` | دالة |
| `لمستوديو_هيستوري_تشات_فروم_هيستوري` | `lmstudio.history.Chat.from_history` | دالة |
| `لمستوديو_اسينك_ابي_افتراضي_TTL` | `lmstudio.async_api.DEFAULT_TTL` | ثابت |
| `لمستوديو_بلوجين_رونير_ENV_كلينت_ID` | `lmstudio.plugin.runner.ENV_CLIENT_ID` | ثابت |
| `لمستوديو_بلوجين_رونير_ENV_كلينت_KEY` | `lmstudio.plugin.runner.ENV_CLIENT_KEY` | ثابت |
| `لمستوديو_تزامن_ابي_افتراضي_TTL` | `lmstudio.sync_api.DEFAULT_TTL` | ثابت |
| `لمستوديو_جسون_ابي_افتراضي_TTL` | `lmstudio.json_api.DEFAULT_TTL` | ثابت |
