Last updated: 2026-12-04

# مكتبة west للغة APL

مكتبة west للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `west`.

## التثبيت

```
عمار مكتبة تحميل west
```

أو من داخل مشروعك:

```apl
استورد west
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `west`، فلازم تكون متسطبة:

```
pip install west
```

## الكلمات اللي بتضيفها

**250 عنصراً عربياً** (الدوال: 207، الثوابت: 43).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `ويست_اب_إعداد_إعداد` | `west.app.config.Config` | دالة |
| `ويست_اب_إعداد_إعداد_ألحق` | `west.app.config.Config.append` | دالة |
| `ويست_اب_إعداد_إعداد_احذف` | `west.app.config.Config.delete` | دالة |
| `ويست_اب_إعداد_إعداد_اقرأ` | `west.app.config.Config.read` | دالة |
| `ويست_اب_إعداد_إعداد_اكتب` | `west.app.config.Config.write` | دالة |
| `ويست_اب_إعداد_إعداد_تشيك_إعداد` | `west.app.config.Config.check_config` | دالة |
| `ويست_اب_إعداد_إعداد_دو_أضف_بارسير` | `west.app.config.Config.do_add_parser` | دالة |
| `ويست_اب_إعداد_إعداد_دو_شغّل` | `west.app.config.Config.do_run` | دالة |
| `ويست_اب_إعداد_إعداد_قائمة` | `west.app.config.Config.list` | دالة |
| `ويست_اب_بروجيكت_بروجيكت_كوماند_سجل_فورماتير` | `west.app.project.ProjectCommandLogFormatter` | دالة |
| `ويست_اب_بروجيكت_بروجيكت_كوماند_سجل_هاندلير` | `west.app.project.ProjectCommandLogHandler` | دالة |
| `ويست_اب_بروجيكت_بروجيكت_كوماند_سجل_هاندلير_يميت` | `west.app.project.ProjectCommandLogHandler.emit` | دالة |
| `ويست_اب_بروجيكت_بروجيكتس_ونكنون` | `west.app.project.projects_unknown` | دالة |
| `ويست_اب_بروجيكت_تأخير_فورمات` | `west.app.project.DelayFormat` | دالة |
| `ويست_اب_بروجيكت_توبدير` | `west.app.project.Topdir` | دالة |
| `ويست_اب_بروجيكت_توبدير_دو_أضف_بارسير` | `west.app.project.Topdir.do_add_parser` | دالة |
| `ويست_اب_بروجيكت_توبدير_دو_شغّل` | `west.app.project.Topdir.do_run` | دالة |
| `ويست_اب_بروجيكت_جريب` | `west.app.project.Grep` | دالة |
| `ويست_اب_بروجيكت_جريب_تول` | `west.app.project.Grep.tool` | دالة |
| `ويست_اب_بروجيكت_جريب_تول_ارجس` | `west.app.project.Grep.tool_args` | دالة |
| `ويست_اب_بروجيكت_جريب_تول_مسار` | `west.app.project.Grep.tool_path` | دالة |
| `ويست_اب_بروجيكت_جريب_دو_أضف_بارسير` | `west.app.project.Grep.do_add_parser` | دالة |
| `ويست_اب_بروجيكت_جريب_دو_شغّل` | `west.app.project.Grep.do_run` | دالة |
| `ويست_اب_بروجيكت_حدّث` | `west.app.project.Update` | دالة |
| `ويست_اب_بروجيكت_حدّث_إنشاء_اوتو_ذاكرة_مؤقتة_معلومات` | `west.app.project.Update.create_auto_cache_info` | دالة |
| `ويست_اب_بروجيكت_حدّث_بروجيكت_اوتو_ذاكرة_مؤقتة` | `west.app.project.Update.project_auto_cache` | دالة |
| `ويست_اب_بروجيكت_حدّث_بروجيكت_ذاكرة_مؤقتة` | `west.app.project.Update.project_cache` | دالة |
| `ويست_اب_بروجيكت_حدّث_بروجيكت_هل_اكتيف` | `west.app.project.Update.project_is_active` | دالة |
| `ويست_اب_بروجيكت_حدّث_بوست_تشيكاوت_هيلب` | `west.app.project.Update.post_checkout_help` | دالة |
| `ويست_اب_بروجيكت_حدّث_توبليفيل_بروجيكتس` | `west.app.project.Update.toplevel_projects` | دالة |
| `ويست_اب_بروجيكت_حدّث_حدّث` | `west.app.project.Update.update` | دالة |
| `ويست_اب_بروجيكت_حدّث_حدّث_سوبمودوليس` | `west.app.project.Update.update_submodules` | دالة |
| `ويست_اب_بروجيكت_حدّث_حدّث_سوم` | `west.app.project.Update.update_some` | دالة |
| `ويست_اب_بروجيكت_حدّث_حدّث_كل` | `west.app.project.Update.update_all` | دالة |
| `ويست_اب_بروجيكت_حدّث_حدّث_يمبورتير` | `west.app.project.Update.update_importer` | دالة |
| `ويست_اب_بروجيكت_حدّث_دو_أضف_بارسير` | `west.app.project.Update.do_add_parser` | دالة |
| `ويست_اب_بروجيكت_حدّث_دو_شغّل` | `west.app.project.Update.do_run` | دالة |
| `ويست_اب_بروجيكت_حدّث_ديسيد_حدّث_ستراتيجي` | `west.app.project.Update.decide_update_strategy` | دالة |
| `ويست_اب_بروجيكت_حدّث_ضبط_جديد_مانيفيست_ريف` | `west.app.project.Update.set_new_manifest_rev` | دالة |
| `ويست_اب_بروجيكت_حدّث_فيتش` | `west.app.project.Update.fetch` | دالة |
| `ويست_اب_بروجيكت_حدّث_فيتش_ستراتيجي` | `west.app.project.Update.fetch_strategy` | دالة |
| `ويست_اب_بروجيكت_حدّث_كلين_ريفس_ويست` | `west.app.project.Update.clean_refs_west` | دالة |
| `ويست_اب_بروجيكت_حدّث_مانيفيست_ريف_شا` | `west.app.project.Update.manifest_rev_sha` | دالة |
| `ويست_اب_بروجيكت_حدّث_هاندل_اوتو_ذاكرة_مؤقتة` | `west.app.project.Update.handle_auto_cache` | دالة |
| `ويست_اب_بروجيكت_حدّث_ينسور_رأس_وك` | `west.app.project.Update.ensure_head_ok` | دالة |
| `ويست_اب_بروجيكت_حدّث_ينسور_كلونيد` | `west.app.project.Update.ensure_cloned` | دالة |
| `ويست_اب_بروجيكت_حدّث_ينيت_بروجيكت` | `west.app.project.Update.init_project` | دالة |
| `ويست_اب_بروجيكت_حدّث_ينيت_حالة` | `west.app.project.Update.init_state` | دالة |
| `ويست_اب_بروجيكت_ديف` | `west.app.project.Diff` | دالة |
| `ويست_اب_بروجيكت_ديف_دو_أضف_بارسير` | `west.app.project.Diff.do_add_parser` | دالة |
| `ويست_اب_بروجيكت_ديف_دو_شغّل` | `west.app.project.Diff.do_run` | دالة |
| `ويست_اب_بروجيكت_ستاتوس` | `west.app.project.Status` | دالة |
| `ويست_اب_بروجيكت_ستاتوس_دو_أضف_بارسير` | `west.app.project.Status.do_add_parser` | دالة |
| `ويست_اب_بروجيكت_ستاتوس_دو_شغّل` | `west.app.project.Status.do_run` | دالة |
| `ويست_اب_بروجيكت_سيلف_حدّث` | `west.app.project.SelfUpdate` | دالة |
| `ويست_اب_بروجيكت_سيلف_حدّث_دو_أضف_بارسير` | `west.app.project.SelfUpdate.do_add_parser` | دالة |
| `ويست_اب_بروجيكت_سيلف_حدّث_دو_شغّل` | `west.app.project.SelfUpdate.do_run` | دالة |
| `ويست_اب_بروجيكت_فور_كل` | `west.app.project.ForAll` | دالة |
| `ويست_اب_بروجيكت_فور_كل_دو_أضف_بارسير` | `west.app.project.ForAll.do_add_parser` | دالة |
| `ويست_اب_بروجيكت_فور_كل_دو_شغّل` | `west.app.project.ForAll.do_run` | دالة |
| `ويست_اب_بروجيكت_قائمة` | `west.app.project.List` | دالة |
| `ويست_اب_بروجيكت_قائمة_دو_أضف_بارسير` | `west.app.project.List.do_add_parser` | دالة |
| `ويست_اب_بروجيكت_قائمة_دو_شغّل` | `west.app.project.List.do_run` | دالة |
| `ويست_اب_بروجيكت_كومبار` | `west.app.project.Compare` | دالة |
| `ويست_اب_بروجيكت_كومبار_برينت_ريف_معلومات` | `west.app.project.Compare.print_rev_info` | دالة |
| `ويست_اب_بروجيكت_كومبار_برينت_ستاتوس` | `west.app.project.Compare.print_status` | دالة |
| `ويست_اب_بروجيكت_كومبار_دو_أضف_بارسير` | `west.app.project.Compare.do_add_parser` | دالة |
| `ويست_اب_بروجيكت_كومبار_دو_شغّل` | `west.app.project.Compare.do_run` | دالة |
| `ويست_اب_بروجيكت_كومبار_كومبار` | `west.app.project.Compare.compare` | دالة |
| `ويست_اب_بروجيكت_مانيفيست_كوماند` | `west.app.project.ManifestCommand` | دالة |
| `ويست_اب_بروجيكت_مانيفيست_كوماند_دو_أضف_بارسير` | `west.app.project.ManifestCommand.do_add_parser` | دالة |
| `ويست_اب_بروجيكت_مانيفيست_كوماند_دو_شغّل` | `west.app.project.ManifestCommand.do_run` | دالة |
| `ويست_اب_بروجيكت_ينيت` | `west.app.project.Init` | دالة |
| `ويست_اب_بروجيكت_ينيت_إنشاء` | `west.app.project.Init.create` | دالة |
| `ويست_اب_بروجيكت_ينيت_بوتستراب` | `west.app.project.Init.bootstrap` | دالة |
| `ويست_اب_بروجيكت_ينيت_دو_أضف_بارسير` | `west.app.project.Init.do_add_parser` | دالة |
| `ويست_اب_بروجيكت_ينيت_دو_شغّل` | `west.app.project.Init.do_run` | دالة |
| `ويست_اب_بروجيكت_ينيت_دي_الريدي` | `west.app.project.Init.die_already` | دالة |
| `ويست_اب_بروجيكت_ينيت_لوكال` | `west.app.project.Init.local` | دالة |
| `ويست_اب_مين_ادجوست_كوماند_فيربوسيتي` | `west.app.main.adjust_command_verbosity` | دالة |
| `ويست_اب_مين_الياس` | `west.app.main.Alias` | دالة |
| `ويست_اب_مين_الياس_دو_أضف_بارسير` | `west.app.main.Alias.do_add_parser` | دالة |
| `ويست_اب_مين_الياس_دو_شغّل` | `west.app.main.Alias.do_run` | دالة |
| `ويست_اب_مين_بارس_يرلي_ارجس` | `west.app.main.parse_early_args` | دالة |
| `ويست_اب_مين_سجل_فورماتير` | `west.app.main.LogFormatter` | دالة |
| `ويست_اب_مين_سجل_هاندلير` | `west.app.main.LogHandler` | دالة |
| `ويست_اب_مين_سجل_هاندلير_يميت` | `west.app.main.LogHandler.emit` | دالة |
| `ويست_اب_مين_فرّغ_تراسيباك` | `west.app.main.dump_traceback` | دالة |
| `ويست_اب_مين_مف_مسج` | `west.app.main.mve_msg` | دالة |
| `ويست_اب_مين_مي_مسج` | `west.app.main.mie_msg` | دالة |
| `ويست_اب_مين_مين` | `west.app.main.main` | دالة |
| `ويست_اب_مين_هيلب` | `west.app.main.Help` | دالة |
| `ويست_اب_مين_هيلب_دو_أضف_بارسير` | `west.app.main.Help.do_add_parser` | دالة |
| `ويست_اب_مين_هيلب_دو_شغّل` | `west.app.main.Help.do_run` | دالة |
| `ويست_اب_مين_ويست_اب` | `west.app.main.WestApp` | دالة |
| `ويست_اب_مين_ويست_اب_برينت_وساج_اند_يكسيت` | `west.app.main.WestApp.print_usage_and_exit` | دالة |
| `ويست_اب_مين_ويست_اب_حمّل_الياسيس` | `west.app.main.WestApp.load_aliases` | دالة |
| `ويست_اب_مين_ويست_اب_حمّل_مانيفيست` | `west.app.main.WestApp.load_manifest` | دالة |
| `ويست_اب_مين_ويست_اب_حمّل_يكستينسيون_سبيكس` | `west.app.main.WestApp.load_extension_specs` | دالة |
| `ويست_اب_مين_ويست_اب_سيتوب_بارسيرس` | `west.app.main.WestApp.setup_parsers` | دالة |
| `ويست_اب_مين_ويست_اب_سيتوب_ويست_تسجيل` | `west.app.main.WestApp.setup_west_logging` | دالة |
| `ويست_اب_مين_ويست_اب_شغّل` | `west.app.main.WestApp.run` | دالة |
| `ويست_اب_مين_ويست_اب_شغّل_بويلتين` | `west.app.main.WestApp.run_builtin` | دالة |
| `ويست_اب_مين_ويست_اب_شغّل_كوماند` | `west.app.main.WestApp.run_command` | دالة |
| `ويست_اب_مين_ويست_اب_شغّل_يكستينسيون` | `west.app.main.WestApp.run_extension` | دالة |
| `ويست_اب_مين_ويست_اب_ضبط_زيفير_أساس` | `west.app.main.WestApp.set_zephyr_base` | دالة |
| `ويست_اب_مين_ويست_اب_ماك_بارسيرس` | `west.app.main.WestApp.make_parsers` | دالة |
| `ويست_اب_مين_ويست_اب_هاندل_بويلتين_مانيفيست_حمّل_ير` | `west.app.main.WestApp.handle_builtin_manifest_load_err` | دالة |
| `ويست_اب_مين_ويست_اب_هاندل_ونكنون_كوماند` | `west.app.main.WestApp.handle_unknown_command` | دالة |
| `ويست_اب_مين_ويست_اب_هاندل_يرلي_ارج_يرورس` | `west.app.main.WestApp.handle_early_arg_errors` | دالة |
| `ويست_اب_مين_ويست_اب_هاندل_يكستينسيون_كوماند_خطأ` | `west.app.main.WestApp.handle_extension_command_error` | دالة |
| `ويست_اب_مين_ويست_ارجومينت_بارسير` | `west.app.main.WestArgumentParser` | دالة |
| `ويست_اب_مين_ويست_ارجومينت_بارسير_أضف_ارجومينت` | `west.app.main.WestArgumentParser.add_argument` | دالة |
| `ويست_اب_مين_ويست_ارجومينت_بارسير_برينت_هيلب` | `west.app.main.WestArgumentParser.print_help` | دالة |
| `ويست_اب_مين_ويست_ارجومينت_بارسير_خطأ` | `west.app.main.WestArgumentParser.error` | دالة |
| `ويست_اب_مين_ويست_ارجومينت_بارسير_فورمات_ثينج_اند_هيلب` | `west.app.main.WestArgumentParser.format_thing_and_help` | دالة |
| `ويست_اب_مين_ويست_ارجومينت_بارسير_فورمات_كوماند` | `west.app.main.WestArgumentParser.format_command` | دالة |
| `ويست_اب_مين_ويست_ارجومينت_بارسير_فورمات_هيلب` | `west.app.main.WestArgumentParser.format_help` | دالة |
| `ويست_اب_مين_ويست_ارجومينت_بارسير_فورمات_ويست_وبتيونال` | `west.app.main.WestArgumentParser.format_west_optional` | دالة |
| `ويست_اب_مين_ويست_ارجومينت_بارسير_فورمات_يكستينسيون_سبيك` | `west.app.main.WestArgumentParser.format_extension_spec` | دالة |
| `ويست_اب_مين_ويست_هيلب_اكتيون` | `west.app.main.WestHelpAction` | دالة |
| `ويست_اب_مين_يرلي_ارجس` | `west.app.main.EarlyArgs` | دالة |
| `ويست_سجل_بانير` | `west.log.banner` | دالة |
| `ويست_سجل_دبج` | `west.log.dbg` | دالة |
| `ويست_سجل_دي` | `west.log.die` | دالة |
| `ويست_سجل_ديبريكاتيد` | `west.log.deprecated` | دالة |
| `ويست_سجل_سمال_بانير` | `west.log.small_banner` | دالة |
| `ويست_سجل_ضبط_فيربوسيتي` | `west.log.set_verbosity` | دالة |
| `ويست_سجل_مسج` | `west.log.msg` | دالة |
| `ويست_سجل_ورن` | `west.log.wrn` | دالة |
| `ويست_سجل_وس_كولور` | `west.log.use_color` | دالة |
| `ويست_سجل_ير` | `west.log.err` | دالة |
| `ويست_سجل_ينف` | `west.log.inf` | دالة |
| `ويست_كوماندس_فيربوسيتي` | `west.commands.Verbosity` | دالة |
| `ويست_كوماندس_كوماند_خطأ` | `west.commands.CommandError` | دالة |
| `ويست_كوماندس_كوماند_كونتيكست_خطأ` | `west.commands.CommandContextError` | دالة |
| `ويست_كوماندس_ويست_كوماند` | `west.commands.WestCommand` | دالة |
| `ويست_كوماندس_ويست_كوماند_أضف_بارسير` | `west.commands.WestCommand.add_parser` | دالة |
| `ويست_كوماندس_ويست_كوماند_أضف_بر_شغّل_هوك` | `west.commands.WestCommand.add_pre_run_hook` | دالة |
| `ويست_كوماندس_ويست_كوماند_بانير` | `west.commands.WestCommand.banner` | دالة |
| `ويست_كوماندس_ويست_كوماند_تشيك_استدعاء` | `west.commands.WestCommand.check_call` | دالة |
| `ويست_كوماندس_ويست_كوماند_تشيك_اوتبوت` | `west.commands.WestCommand.check_output` | دالة |
| `ويست_كوماندس_ويست_كوماند_دبج` | `west.commands.WestCommand.dbg` | دالة |
| `ويست_كوماندس_ويست_كوماند_دو_أضف_بارسير` | `west.commands.WestCommand.do_add_parser` | دالة |
| `ويست_كوماندس_ويست_كوماند_دو_شغّل` | `west.commands.WestCommand.do_run` | دالة |
| `ويست_كوماندس_ويست_كوماند_دي` | `west.commands.WestCommand.die` | دالة |
| `ويست_كوماندس_ويست_كوماند_دي_يف_نو_جيت` | `west.commands.WestCommand.die_if_no_git` | دالة |
| `ويست_كوماندس_ويست_كوماند_سمال_بانير` | `west.commands.WestCommand.small_banner` | دالة |
| `ويست_كوماندس_ويست_كوماند_شغّل` | `west.commands.WestCommand.run` | دالة |
| `ويست_كوماندس_ويست_كوماند_شغّل_سوبروسيس` | `west.commands.WestCommand.run_subprocess` | دالة |
| `ويست_كوماندس_ويست_كوماند_ورن` | `west.commands.WestCommand.wrn` | دالة |
| `ويست_كوماندس_ويست_كوماند_ير` | `west.commands.WestCommand.err` | دالة |
| `ويست_كوماندس_ويست_كوماند_ينف` | `west.commands.WestCommand.inf` | دالة |
| `ويست_كوماندس_ويست_يكست_كوماند_سبيك` | `west.commands.WestExtCommandSpec` | دالة |
| `ويست_كوماندس_يكستينسيون_كوماند_خطأ` | `west.commands.ExtensionCommandError` | دالة |
| `ويست_كوماندس_يكستينسيون_كوماندس` | `west.commands.extension_commands` | دالة |
| `ويست_كونفيجوراتيون_إعداد_ملف` | `west.configuration.ConfigFile` | دالة |
| `ويست_كونفيجوراتيون_احذف_إعداد` | `west.configuration.delete_config` | دالة |
| `ويست_كونفيجوراتيون_اقرأ_إعداد` | `west.configuration.read_config` | دالة |
| `ويست_كونفيجوراتيون_حدّث_إعداد` | `west.configuration.update_config` | دالة |
| `ويست_كونفيجوراتيون_كونفيجوراتيون` | `west.configuration.Configuration` | دالة |
| `ويست_كونفيجوراتيون_كونفيجوراتيون_احذف` | `west.configuration.Configuration.delete` | دالة |
| `ويست_كونفيجوراتيون_كونفيجوراتيون_جلب` | `west.configuration.Configuration.get` | دالة |
| `ويست_كونفيجوراتيون_كونفيجوراتيون_جيتبولين` | `west.configuration.Configuration.getboolean` | دالة |
| `ويست_كونفيجوراتيون_كونفيجوراتيون_جيتفلوت` | `west.configuration.Configuration.getfloat` | دالة |
| `ويست_كونفيجوراتيون_كونفيجوراتيون_جيتينت` | `west.configuration.Configuration.getint` | دالة |
| `ويست_كونفيجوراتيون_كونفيجوراتيون_ضبط` | `west.configuration.Configuration.set` | دالة |
| `ويست_كونفيجوراتيون_كونفيجوراتيون_عناصر` | `west.configuration.Configuration.items` | دالة |
| `ويست_كونفيجوراتيون_مالفورميد_إعداد` | `west.configuration.MalformedConfig` | دالة |
| `ويست_مانيفيست_PFR` | `west.manifest.PFR` | دالة |
| `ويست_مانيفيست_بروجيكت` | `west.manifest.Project` | دالة |
| `ويست_مانيفيست_بروجيكت_اس_قاموس` | `west.manifest.Project.as_dict` | دالة |
| `ويست_مانيفيست_بروجيكت_اقرأ_عند` | `west.manifest.Project.read_at` | دالة |
| `ويست_مانيفيست_بروجيكت_جيت` | `west.manifest.Project.git` | دالة |
| `ويست_مانيفيست_بروجيكت_شا` | `west.manifest.Project.sha` | دالة |
| `ويست_مانيفيست_بروجيكت_صفّي_يلت` | `west.manifest.ProjectFilterElt` | دالة |
| `ويست_مانيفيست_بروجيكت_ليستدير_عند` | `west.manifest.Project.listdir_at` | دالة |
| `ويست_مانيفيست_بروجيكت_هل_انسيستور_من` | `west.manifest.Project.is_ancestor_of` | دالة |
| `ويست_مانيفيست_بروجيكت_هل_كلونيد` | `west.manifest.Project.is_cloned` | دالة |
| `ويست_مانيفيست_بروجيكت_هل_وب_إلى_تاريخ` | `west.manifest.Project.is_up_to_date` | دالة |
| `ويست_مانيفيست_بروجيكت_هل_وب_إلى_تاريخ_ويث` | `west.manifest.Project.is_up_to_date_with` | دالة |
| `ويست_مانيفيست_سوبمودول` | `west.manifest.Submodule` | دالة |
| `ويست_مانيفيست_فاليدات` | `west.manifest.validate` | دالة |
| `ويست_مانيفيست_مالفورميد_مانيفيست` | `west.manifest.MalformedManifest` | دالة |
| `ويست_مانيفيست_مانيفيست` | `west.manifest.Manifest` | دالة |
| `ويست_مانيفيست_مانيفيست_اس_فروزين_قاموس` | `west.manifest.Manifest.as_frozen_dict` | دالة |
| `ويست_مانيفيست_مانيفيست_اس_فروزين_يامل` | `west.manifest.Manifest.as_frozen_yaml` | دالة |
| `ويست_مانيفيست_مانيفيست_اس_قاموس` | `west.manifest.Manifest.as_dict` | دالة |
| `ويست_مانيفيست_مانيفيست_اس_يامل` | `west.manifest.Manifest.as_yaml` | دالة |
| `ويست_مانيفيست_مانيفيست_بروجيكت` | `west.manifest.ManifestProject` | دالة |
| `ويست_مانيفيست_مانيفيست_بروجيكت_اس_قاموس` | `west.manifest.ManifestProject.as_dict` | دالة |
| `ويست_مانيفيست_مانيفيست_جلب_بروجيكتس` | `west.manifest.Manifest.get_projects` | دالة |
| `ويست_مانيفيست_مانيفيست_فروم_بيانات` | `west.manifest.Manifest.from_data` | دالة |
| `ويست_مانيفيست_مانيفيست_فروم_توبدير` | `west.manifest.Manifest.from_topdir` | دالة |
| `ويست_مانيفيست_مانيفيست_فروم_ملف` | `west.manifest.Manifest.from_file` | دالة |
| `ويست_مانيفيست_مانيفيست_فيرسيون_خطأ` | `west.manifest.ManifestVersionError` | دالة |
| `ويست_مانيفيست_مانيفيست_مسار` | `west.manifest.manifest_path` | دالة |
| `ويست_مانيفيست_مانيفيست_هل_اكتيف` | `west.manifest.Manifest.is_active` | دالة |
| `ويست_مانيفيست_مانيفيست_يمبورت_فيليد` | `west.manifest.ManifestImportFailed` | دالة |
| `ويست_مانيفيست_هل_جمّع` | `west.manifest.is_group` | دالة |
| `ويست_مانيفيست_يمبورت_علم` | `west.manifest.ImportFlag` | دالة |
| `ويست_وتيل_كوت_ش_قائمة` | `west.util.quote_sh_list` | دالة |
| `ويست_وتيل_وراب` | `west.util.wrap` | دالة |
| `ويست_وتيل_ويست_توبدير` | `west.util.west_topdir` | دالة |
| `ويست_وتيل_ويست_دير` | `west.util.west_dir` | دالة |
| `ويست_وتيل_ويست_نوت_فاوند` | `west.util.WestNotFound` | دالة |
| `ويست_وتيل_يسكابيس_ديريكتوري` | `west.util.escapes_directory` | دالة |
| `ويست_اب_إعداد_إعداد_ديسكريبتيون` | `west.app.config.CONFIG_DESCRIPTION` | ثابت |
| `ويست_اب_إعداد_إعداد_يبيلوج` | `west.app.config.CONFIG_EPILOG` | ثابت |
| `ويست_اب_بروجيكت_GREP_يبيلوج` | `west.app.project.GREP_EPILOG` | ثابت |
| `ويست_اب_بروجيكت_QUAL_REFS` | `west.app.project.QUAL_REFS` | ثابت |
| `ويست_اب_بروجيكت_QUAL_مانيفيست_REV` | `west.app.project.QUAL_MANIFEST_REV` | ثابت |
| `ويست_اب_بروجيكت_WEST_DIR` | `west.app.project.WEST_DIR` | ثابت |
| `ويست_اب_بروجيكت_اكتيف_بروجيكتس_HELP` | `west.app.project.ACTIVE_PROJECTS_HELP` | ثابت |
| `ويست_اب_بروجيكت_اكتيف_كلونيد_بروجيكتس_HELP` | `west.app.project.ACTIVE_CLONED_PROJECTS_HELP` | ثابت |
| `ويست_اب_بروجيكت_جريب_افتراضي_TOOL` | `west.app.project.Grep.DEFAULT_TOOL` | ثابت |
| `ويست_اب_بروجيكت_مانيفيست_REV` | `west.app.project.MANIFEST_REV` | ثابت |
| `ويست_اب_بروجيكت_مانيفيست_URL_افتراضي` | `west.app.project.MANIFEST_URL_DEFAULT` | ثابت |
| `ويست_اب_مين_مانيفيست_REV_برانتش` | `west.app.main.MANIFEST_REV_BRANCH` | ثابت |
| `ويست_سجل_ERR_COLOR` | `west.log.ERR_COLOR` | ثابت |
| `ويست_سجل_INF_COLOR` | `west.log.INF_COLOR` | ثابت |
| `ويست_سجل_WRN_COLOR` | `west.log.WRN_COLOR` | ثابت |
| `ويست_سجل_فيربوس` | `west.log.VERBOSE` | ثابت |
| `ويست_سجل_فيربوس_NONE` | `west.log.VERBOSE_NONE` | ثابت |
| `ويست_سجل_فيربوس_VERY` | `west.log.VERBOSE_VERY` | ثابت |
| `ويست_سجل_فيربوس_نورمال` | `west.log.VERBOSE_NORMAL` | ثابت |
| `ويست_سجل_فيربوس_يكستريم` | `west.log.VERBOSE_EXTREME` | ثابت |
| `ويست_كوماندس_ERR_COLOR` | `west.commands.ERR_COLOR` | ثابت |
| `ويست_كوماندس_INF_COLOR` | `west.commands.INF_COLOR` | ثابت |
| `ويست_كوماندس_WRN_COLOR` | `west.commands.WRN_COLOR` | ثابت |
| `ويست_كوماندس_فيربوسيتي_DBG` | `west.commands.Verbosity.DBG` | ثابت |
| `ويست_كوماندس_فيربوسيتي_DBG_MORE` | `west.commands.Verbosity.DBG_MORE` | ثابت |
| `ويست_كوماندس_فيربوسيتي_DBG_يكستريم` | `west.commands.Verbosity.DBG_EXTREME` | ثابت |
| `ويست_كوماندس_فيربوسيتي_ERR` | `west.commands.Verbosity.ERR` | ثابت |
| `ويست_كوماندس_فيربوسيتي_INF` | `west.commands.Verbosity.INF` | ثابت |
| `ويست_كوماندس_فيربوسيتي_QUIET` | `west.commands.Verbosity.QUIET` | ثابت |
| `ويست_كوماندس_فيربوسيتي_WRN` | `west.commands.Verbosity.WRN` | ثابت |
| `ويست_كونفيجوراتيون_TYPE_تشيكينج` | `west.configuration.TYPE_CHECKING` | ثابت |
| `ويست_كونفيجوراتيون_WEST_DIR` | `west.configuration.WEST_DIR` | ثابت |
| `ويست_مانيفيست_QUAL_REFS_WEST` | `west.manifest.QUAL_REFS_WEST` | ثابت |
| `ويست_مانيفيست_QUAL_مانيفيست_REV_برانتش` | `west.manifest.QUAL_MANIFEST_REV_BRANCH` | ثابت |
| `ويست_مانيفيست_TYPE_تشيكينج` | `west.manifest.TYPE_CHECKING` | ثابت |
| `ويست_مانيفيست_ستشيما_فيرسيون` | `west.manifest.SCHEMA_VERSION` | ثابت |
| `ويست_مانيفيست_مانيفيست_REV_برانتش` | `west.manifest.MANIFEST_REV_BRANCH` | ثابت |
| `ويست_مانيفيست_مانيفيست_بروجيكت_INDEX` | `west.manifest.MANIFEST_PROJECT_INDEX` | ثابت |
| `ويست_مانيفيست_يمبورت_علم_FORCE_بروجيكتس` | `west.manifest.ImportFlag.FORCE_PROJECTS` | ثابت |
| `ويست_مانيفيست_يمبورت_علم_افتراضي` | `west.manifest.ImportFlag.DEFAULT` | ثابت |
| `ويست_مانيفيست_يمبورت_علم_يجنور` | `west.manifest.ImportFlag.IGNORE` | ثابت |
| `ويست_مانيفيست_يمبورت_علم_يجنور_بروجيكتس` | `west.manifest.ImportFlag.IGNORE_PROJECTS` | ثابت |
| `ويست_وتيل_WEST_DIR` | `west.util.WEST_DIR` | ثابت |
