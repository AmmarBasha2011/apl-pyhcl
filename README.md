Last updated: 2026-12-04

# مكتبة pyhcl للغة APL

مكتبة hcl للغة APL. كلمات عربية للغة APL تلف حزمة Python الحقيقية `hcl`.

## التثبيت

```
عمار مكتبة تحميل pyhcl
```

أو من داخل مشروعك:

```apl
استورد hcl
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `hcl`، فلازم تكون متسطبة:

```
pip install pyhcl
```

## الكلمات اللي بتضيفها

**224 عنصراً عربياً** (الدوال: 222، الثوابت: 2).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `هكل_ابي_حمّل` | `hcl.api.load` | دالة |
| `هكل_ابي_دومبس` | `hcl.api.dumps` | دالة |
| `هكل_ابي_لودس` | `hcl.api.loads` | دالة |
| `هكل_ابي_هل_هكل` | `hcl.api.isHcl` | دالة |
| `هكل_ابي_و` | `hcl.api.u` | دالة |
| `هكل_بارسير_هكل_بارسير` | `hcl.parser.HclParser` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_بلوك_0` | `hcl.parser.HclParser.p_block_0` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_بلوك_1` | `hcl.parser.HclParser.p_block_1` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_بولينيكسب_0` | `hcl.parser.HclParser.p_booleanexp_0` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_توب` | `hcl.parser.HclParser.p_top` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_خطأ` | `hcl.parser.HclParser.p_error` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_رقم_0` | `hcl.parser.HclParser.p_number_0` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_رقم_1` | `hcl.parser.HclParser.p_number_1` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_رقم_2` | `hcl.parser.HclParser.p_number_2` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_رقم_3` | `hcl.parser.HclParser.p_number_3` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_رقم_4` | `hcl.parser.HclParser.p_number_4` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_رقم_5` | `hcl.parser.HclParser.p_number_5` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_رقم_6` | `hcl.parser.HclParser.p_number_6` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_رقم_7` | `hcl.parser.HclParser.p_number_7` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_صحيح_0` | `hcl.parser.HclParser.p_int_0` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_صحيح_1` | `hcl.parser.HclParser.p_int_1` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_عشري_0` | `hcl.parser.HclParser.p_float_0` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_عشري_1` | `hcl.parser.HclParser.p_float_1` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_فونكتيون_0` | `hcl.parser.HclParser.p_function_0` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_فونكتيون_1` | `hcl.parser.HclParser.p_function_1` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_فونكتيون_2` | `hcl.parser.HclParser.p_function_2` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_فونكتيون_3` | `hcl.parser.HclParser.p_function_3` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_قائمة_0` | `hcl.parser.HclParser.p_list_0` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_قائمة_1` | `hcl.parser.HclParser.p_list_1` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_قائمة_2` | `hcl.parser.HclParser.p_list_2` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_قائمة_من_ليستس_0` | `hcl.parser.HclParser.p_list_of_lists_0` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_قائمة_من_ليستس_1` | `hcl.parser.HclParser.p_list_of_lists_1` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_كومينت_0` | `hcl.parser.HclParser.p_comment_0` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_ليستيتيم_0` | `hcl.parser.HclParser.p_listitem_0` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_ليستيتيم_1` | `hcl.parser.HclParser.p_listitem_1` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_ليستيتيمس_0` | `hcl.parser.HclParser.p_listitems_0` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_ليستيتيمس_1` | `hcl.parser.HclParser.p_listitems_1` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_ليستيتيمس_2` | `hcl.parser.HclParser.p_listitems_2` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_ليستيتيمس_3` | `hcl.parser.HclParser.p_listitems_3` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_ليستيتيمس_4` | `hcl.parser.HclParser.p_listitems_4` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_ليستيتيمس_5` | `hcl.parser.HclParser.p_listitems_5` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_وبجيكت_0` | `hcl.parser.HclParser.p_object_0` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_وبجيكت_1` | `hcl.parser.HclParser.p_object_1` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_وبجيكت_2` | `hcl.parser.HclParser.p_object_2` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_وبجيكتبراكيتس_0` | `hcl.parser.HclParser.p_objectbrackets_0` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_وبجيكتبراكيتس_1` | `hcl.parser.HclParser.p_objectbrackets_1` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_وبجيكتكي_0` | `hcl.parser.HclParser.p_objectkey_0` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_وبجيكتكي_1` | `hcl.parser.HclParser.p_objectkey_1` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_وبجيكتليست_0` | `hcl.parser.HclParser.p_objectlist_0` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_وبجيكتليست_1` | `hcl.parser.HclParser.p_objectlist_1` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_وبجيكتليست_2` | `hcl.parser.HclParser.p_objectlist_2` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_وبجيكتيتيم_0` | `hcl.parser.HclParser.p_objectitem_0` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_وبجيكتيتيم_1` | `hcl.parser.HclParser.p_objectitem_1` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_وبجيكتيتيم_2` | `hcl.parser.HclParser.p_objectitem_2` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_وبيراتور_0` | `hcl.parser.HclParser.p_operator_0` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_يكسب_0` | `hcl.parser.HclParser.p_exp_0` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_يكسب_1` | `hcl.parser.HclParser.p_exp_1` | دالة |
| `هكل_بارسير_هكل_بارسير_ب_يمبتي_0` | `hcl.parser.HclParser.p_empty_0` | دالة |
| `هكل_بارسير_هكل_بارسير_بارس` | `hcl.parser.HclParser.parse` | دالة |
| `هكل_بارسير_هكل_بارسير_برينت_ب` | `hcl.parser.HclParser.print_p` | دالة |
| `هكل_بارسير_هكل_بارسير_سطّح` | `hcl.parser.HclParser.flatten` | دالة |
| `هكل_بارسير_هكل_بارسير_وبجيكتليست_فلات` | `hcl.parser.HclParser.objectlist_flat` | دالة |
| `هكل_بارسير_يتيريتيمس` | `hcl.parser.iteritems` | دالة |
| `هكل_بلي_ليكس_TOKEN` | `hcl.ply.lex.TOKEN` | دالة |
| `هكل_بلي_ليكس_بلي_لوجير` | `hcl.ply.lex.PlyLogger` | دالة |
| `هكل_بلي_ليكس_بلي_لوجير_خطأ` | `hcl.ply.lex.PlyLogger.error` | دالة |
| `هكل_بلي_ليكس_بلي_لوجير_ديبوج` | `hcl.ply.lex.PlyLogger.debug` | دالة |
| `هكل_بلي_ليكس_بلي_لوجير_كريتيكال` | `hcl.ply.lex.PlyLogger.critical` | دالة |
| `هكل_بلي_ليكس_بلي_لوجير_معلومات` | `hcl.ply.lex.PlyLogger.info` | دالة |
| `هكل_بلي_ليكس_بلي_لوجير_وارنينج` | `hcl.ply.lex.PlyLogger.warning` | دالة |
| `هكل_بلي_ليكس_جلب_كالير_مودول_قاموس` | `hcl.ply.lex.get_caller_module_dict` | دالة |
| `هكل_بلي_ليكس_رونمين` | `hcl.ply.lex.runmain` | دالة |
| `هكل_بلي_ليكس_ليكس` | `hcl.ply.lex.lex` | دالة |
| `هكل_بلي_ليكس_ليكس_توكين` | `hcl.ply.lex.LexToken` | دالة |
| `هكل_بلي_ليكس_ليكس_خطأ` | `hcl.ply.lex.LexError` | دالة |
| `هكل_بلي_ليكس_ليكسير` | `hcl.ply.lex.Lexer` | دالة |
| `هكل_بلي_ليكس_ليكسير_اسحب_حالة` | `hcl.ply.lex.Lexer.pop_state` | دالة |
| `هكل_بلي_ليكس_ليكسير_التالي` | `hcl.ply.lex.Lexer.next` | دالة |
| `هكل_بلي_ليكس_ليكسير_بداية` | `hcl.ply.lex.Lexer.begin` | دالة |
| `هكل_بلي_ليكس_ليكسير_بوش_حالة` | `hcl.ply.lex.Lexer.push_state` | دالة |
| `هكل_بلي_ليكس_ليكسير_توكين` | `hcl.ply.lex.Lexer.token` | دالة |
| `هكل_بلي_ليكس_ليكسير_ريدتاب` | `hcl.ply.lex.Lexer.readtab` | دالة |
| `هكل_بلي_ليكس_ليكسير_ريفليكت` | `hcl.ply.lex.LexerReflect` | دالة |
| `هكل_بلي_ليكس_ليكسير_ريفليكت_جلب_توكينس` | `hcl.ply.lex.LexerReflect.get_tokens` | دالة |
| `هكل_بلي_ليكس_ليكسير_ريفليكت_جلب_روليس` | `hcl.ply.lex.LexerReflect.get_rules` | دالة |
| `هكل_بلي_ليكس_ليكسير_ريفليكت_جلب_ستاتيس` | `hcl.ply.lex.LexerReflect.get_states` | دالة |
| `هكل_بلي_ليكس_ليكسير_ريفليكت_جلب_كل` | `hcl.ply.lex.LexerReflect.get_all` | دالة |
| `هكل_بلي_ليكس_ليكسير_ريفليكت_جلب_ليتيرالس` | `hcl.ply.lex.LexerReflect.get_literals` | دالة |
| `هكل_بلي_ليكس_ليكسير_ريفليكت_فاليدات_توكينس` | `hcl.ply.lex.LexerReflect.validate_tokens` | دالة |
| `هكل_بلي_ليكس_ليكسير_ريفليكت_فاليدات_روليس` | `hcl.ply.lex.LexerReflect.validate_rules` | دالة |
| `هكل_بلي_ليكس_ليكسير_ريفليكت_فاليدات_كل` | `hcl.ply.lex.LexerReflect.validate_all` | دالة |
| `هكل_بلي_ليكس_ليكسير_ريفليكت_فاليدات_ليتيرالس` | `hcl.ply.lex.LexerReflect.validate_literals` | دالة |
| `هكل_بلي_ليكس_ليكسير_ريفليكت_فاليدات_مودول` | `hcl.ply.lex.LexerReflect.validate_module` | دالة |
| `هكل_بلي_ليكس_ليكسير_سكيب` | `hcl.ply.lex.Lexer.skip` | دالة |
| `هكل_بلي_ليكس_ليكسير_كلون` | `hcl.ply.lex.Lexer.clone` | دالة |
| `هكل_بلي_ليكس_ليكسير_كورينت_حالة` | `hcl.ply.lex.Lexer.current_state` | دالة |
| `هكل_بلي_ليكس_ليكسير_وريتيتاب` | `hcl.ply.lex.Lexer.writetab` | دالة |
| `هكل_بلي_ليكس_ليكسير_ينبوت` | `hcl.ply.lex.Lexer.input` | دالة |
| `هكل_بلي_ليكس_نول_لوجير` | `hcl.ply.lex.NullLogger` | دالة |
| `هكل_بلي_ياك_LALR_خطأ` | `hcl.ply.yacc.LALRError` | دالة |
| `هكل_بلي_ياك_LR_بارسير` | `hcl.ply.yacc.LRParser` | دالة |
| `هكل_بلي_ياك_LR_بارسير_بارس` | `hcl.ply.yacc.LRParser.parse` | دالة |
| `هكل_بلي_ياك_LR_بارسير_ديسابل_ديفاولتيد_ستاتيس` | `hcl.ply.yacc.LRParser.disable_defaulted_states` | دالة |
| `هكل_بلي_ياك_LR_بارسير_ريستارت` | `hcl.ply.yacc.LRParser.restart` | دالة |
| `هكل_بلي_ياك_LR_بارسير_ضبط_ديفاولتيد_ستاتيس` | `hcl.ply.yacc.LRParser.set_defaulted_states` | دالة |
| `هكل_بلي_ياك_LR_بارسير_يروك` | `hcl.ply.yacc.LRParser.errok` | دالة |
| `هكل_بلي_ياك_LR_تابل` | `hcl.ply.yacc.LRTable` | دالة |
| `هكل_بلي_ياك_LR_تابل_أضف_لالر_لوكاهيدس` | `hcl.ply.yacc.LRTable.add_lalr_lookaheads` | دالة |
| `هكل_بلي_ياك_LR_تابل_أضف_لوكاهيدس` | `hcl.ply.yacc.LRTable.add_lookaheads` | دالة |
| `هكل_بلي_ياك_LR_تابل_بيند_كالابليس` | `hcl.ply.yacc.LRTable.bind_callables` | دالة |
| `هكل_بلي_ياك_LR_تابل_جد_نونتيرمينال_ترانسيتيونس` | `hcl.ply.yacc.LRTable.find_nonterminal_transitions` | دالة |
| `هكل_بلي_ياك_LR_تابل_در_ريلاتيون` | `hcl.ply.yacc.LRTable.dr_relation` | دالة |
| `هكل_بلي_ياك_LR_تابل_ريدس_ريلاتيون` | `hcl.ply.yacc.LRTable.reads_relation` | دالة |
| `هكل_بلي_ياك_LR_تابل_كومبوت_اقرأ_سيتس` | `hcl.ply.yacc.LRTable.compute_read_sets` | دالة |
| `هكل_بلي_ياك_LR_تابل_كومبوت_فولو_سيتس` | `hcl.ply.yacc.LRTable.compute_follow_sets` | دالة |
| `هكل_بلي_ياك_LR_تابل_كومبوت_لوكباك_ينكلوديس` | `hcl.ply.yacc.LRTable.compute_lookback_includes` | دالة |
| `هكل_بلي_ياك_LR_تابل_كومبوت_نولابل_نونتيرمينالس` | `hcl.ply.yacc.LRTable.compute_nullable_nonterminals` | دالة |
| `هكل_بلي_ياك_LR_تابل_لر_0_جوتو` | `hcl.ply.yacc.LRTable.lr0_goto` | دالة |
| `هكل_بلي_ياك_LR_تابل_لر_0_عناصر` | `hcl.ply.yacc.LRTable.lr0_items` | دالة |
| `هكل_بلي_ياك_LR_تابل_لر_0_كلوسور` | `hcl.ply.yacc.LRTable.lr0_closure` | دالة |
| `هكل_بلي_ياك_LR_تابل_لر_بارس_تابل` | `hcl.ply.yacc.LRTable.lr_parse_table` | دالة |
| `هكل_بلي_ياك_LR_عنصر` | `hcl.ply.yacc.LRItem` | دالة |
| `هكل_بلي_ياك_بارس_جرامار` | `hcl.ply.yacc.parse_grammar` | دالة |
| `هكل_بلي_ياك_بارسير_ريفليكت` | `hcl.ply.yacc.ParserReflect` | دالة |
| `هكل_بلي_ياك_بارسير_ريفليكت_جلب_بدء` | `hcl.ply.yacc.ParserReflect.get_start` | دالة |
| `هكل_بلي_ياك_بارسير_ريفليكت_جلب_بريسيدينك` | `hcl.ply.yacc.ParserReflect.get_precedence` | دالة |
| `هكل_بلي_ياك_بارسير_ريفليكت_جلب_بفونكتيونس` | `hcl.ply.yacc.ParserReflect.get_pfunctions` | دالة |
| `هكل_بلي_ياك_بارسير_ريفليكت_جلب_توكينس` | `hcl.ply.yacc.ParserReflect.get_tokens` | دالة |
| `هكل_بلي_ياك_بارسير_ريفليكت_جلب_خطأ_فونك` | `hcl.ply.yacc.ParserReflect.get_error_func` | دالة |
| `هكل_بلي_ياك_بارسير_ريفليكت_جلب_كل` | `hcl.ply.yacc.ParserReflect.get_all` | دالة |
| `هكل_بلي_ياك_بارسير_ريفليكت_سيجناتور` | `hcl.ply.yacc.ParserReflect.signature` | دالة |
| `هكل_بلي_ياك_بارسير_ريفليكت_فاليدات_بدء` | `hcl.ply.yacc.ParserReflect.validate_start` | دالة |
| `هكل_بلي_ياك_بارسير_ريفليكت_فاليدات_بريسيدينك` | `hcl.ply.yacc.ParserReflect.validate_precedence` | دالة |
| `هكل_بلي_ياك_بارسير_ريفليكت_فاليدات_بفونكتيونس` | `hcl.ply.yacc.ParserReflect.validate_pfunctions` | دالة |
| `هكل_بلي_ياك_بارسير_ريفليكت_فاليدات_توكينس` | `hcl.ply.yacc.ParserReflect.validate_tokens` | دالة |
| `هكل_بلي_ياك_بارسير_ريفليكت_فاليدات_خطأ_فونك` | `hcl.ply.yacc.ParserReflect.validate_error_func` | دالة |
| `هكل_بلي_ياك_بارسير_ريفليكت_فاليدات_كل` | `hcl.ply.yacc.ParserReflect.validate_all` | دالة |
| `هكل_بلي_ياك_بارسير_ريفليكت_فاليدات_مودوليس` | `hcl.ply.yacc.ParserReflect.validate_modules` | دالة |
| `هكل_بلي_ياك_برودوكتيون` | `hcl.ply.yacc.Production` | دالة |
| `هكل_بلي_ياك_برودوكتيون_بيند` | `hcl.ply.yacc.Production.bind` | دالة |
| `هكل_بلي_ياك_برودوكتيون_لر_عنصر` | `hcl.ply.yacc.Production.lr_item` | دالة |
| `هكل_بلي_ياك_بلي_لوجير` | `hcl.ply.yacc.PlyLogger` | دالة |
| `هكل_بلي_ياك_بلي_لوجير_خطأ` | `hcl.ply.yacc.PlyLogger.error` | دالة |
| `هكل_بلي_ياك_بلي_لوجير_ديبوج` | `hcl.ply.yacc.PlyLogger.debug` | دالة |
| `هكل_بلي_ياك_بلي_لوجير_كريتيكال` | `hcl.ply.yacc.PlyLogger.critical` | دالة |
| `هكل_بلي_ياك_بلي_لوجير_معلومات` | `hcl.ply.yacc.PlyLogger.info` | دالة |
| `هكل_بلي_ياك_بلي_لوجير_وارنينج` | `hcl.ply.yacc.PlyLogger.warning` | دالة |
| `هكل_بلي_ياك_ترافيرس` | `hcl.ply.yacc.traverse` | دالة |
| `هكل_بلي_ياك_جرامار` | `hcl.ply.yacc.Grammar` | دالة |
| `هكل_بلي_ياك_جرامار_أضف_برودوكتيون` | `hcl.ply.yacc.Grammar.add_production` | دالة |
| `هكل_بلي_ياك_جرامار_بويلد_لريتيمس` | `hcl.ply.yacc.Grammar.build_lritems` | دالة |
| `هكل_بلي_ياك_جرامار_جد_ونريتشابل` | `hcl.ply.yacc.Grammar.find_unreachable` | دالة |
| `هكل_بلي_ياك_جرامار_خطأ` | `hcl.ply.yacc.GrammarError` | دالة |
| `هكل_بلي_ياك_جرامار_ضبط_بدء` | `hcl.ply.yacc.Grammar.set_start` | دالة |
| `هكل_بلي_ياك_جرامار_ضبط_بريسيدينك` | `hcl.ply.yacc.Grammar.set_precedence` | دالة |
| `هكل_بلي_ياك_جرامار_كومبوت_أول` | `hcl.ply.yacc.Grammar.compute_first` | دالة |
| `هكل_بلي_ياك_جرامار_كومبوت_فولو` | `hcl.ply.yacc.Grammar.compute_follow` | دالة |
| `هكل_بلي_ياك_جرامار_ونديفينيد_سيمبولس` | `hcl.ply.yacc.Grammar.undefined_symbols` | دالة |
| `هكل_بلي_ياك_جرامار_ونوسيد_بريسيدينك` | `hcl.ply.yacc.Grammar.unused_precedence` | دالة |
| `هكل_بلي_ياك_جرامار_ونوسيد_تيرمينالس` | `hcl.ply.yacc.Grammar.unused_terminals` | دالة |
| `هكل_بلي_ياك_جرامار_ونوسيد_روليس` | `hcl.ply.yacc.Grammar.unused_rules` | دالة |
| `هكل_بلي_ياك_جرامار_ينفينيت_سيكليس` | `hcl.ply.yacc.Grammar.infinite_cycles` | دالة |
| `هكل_بلي_ياك_جلب_كالير_مودول_قاموس` | `hcl.ply.yacc.get_caller_module_dict` | دالة |
| `هكل_بلي_ياك_ديجراف` | `hcl.ply.yacc.digraph` | دالة |
| `هكل_بلي_ياك_ريغتموست_تيرمينال` | `hcl.ply.yacc.rightmost_terminal` | دالة |
| `هكل_بلي_ياك_فورمات_ستاك_ينتري` | `hcl.ply.yacc.format_stack_entry` | دالة |
| `هكل_بلي_ياك_فورمات_نتيجة` | `hcl.ply.yacc.format_result` | دالة |
| `هكل_بلي_ياك_نول_لوجير` | `hcl.ply.yacc.NullLogger` | دالة |
| `هكل_بلي_ياك_ياك` | `hcl.ply.yacc.yacc` | دالة |
| `هكل_بلي_ياك_ياك_برودوكتيون` | `hcl.ply.yacc.YaccProduction` | دالة |
| `هكل_بلي_ياك_ياك_برودوكتيون_خطأ` | `hcl.ply.yacc.YaccProduction.error` | دالة |
| `هكل_بلي_ياك_ياك_برودوكتيون_ضبط_ليكسبوس` | `hcl.ply.yacc.YaccProduction.set_lexpos` | دالة |
| `هكل_بلي_ياك_ياك_برودوكتيون_ضبط_لينينو` | `hcl.ply.yacc.YaccProduction.set_lineno` | دالة |
| `هكل_بلي_ياك_ياك_برودوكتيون_ليكسبان` | `hcl.ply.yacc.YaccProduction.lexspan` | دالة |
| `هكل_بلي_ياك_ياك_برودوكتيون_ليكسبوس` | `hcl.ply.yacc.YaccProduction.lexpos` | دالة |
| `هكل_بلي_ياك_ياك_برودوكتيون_لينيسبان` | `hcl.ply.yacc.YaccProduction.linespan` | دالة |
| `هكل_بلي_ياك_ياك_برودوكتيون_لينينو` | `hcl.ply.yacc.YaccProduction.lineno` | دالة |
| `هكل_بلي_ياك_ياك_خطأ` | `hcl.ply.yacc.YaccError` | دالة |
| `هكل_بلي_ياك_ياك_سيمبول` | `hcl.ply.yacc.YaccSymbol` | دالة |
| `هكل_ليكسير_ليكسير` | `hcl.lexer.Lexer` | دالة |
| `هكل_ليكسير_ليكسير_ت_BOOL` | `hcl.lexer.Lexer.t_BOOL` | دالة |
| `هكل_ليكسير_ليكسير_ت_COLON` | `hcl.lexer.Lexer.t_COLON` | دالة |
| `هكل_ليكسير_ليكسير_ت_COMMA` | `hcl.lexer.Lexer.t_COMMA` | دالة |
| `هكل_ليكسير_ليكسير_ت_EPLUS` | `hcl.lexer.Lexer.t_EPLUS` | دالة |
| `هكل_ليكسير_ليكسير_ت_EQ` | `hcl.lexer.Lexer.t_EQ` | دالة |
| `هكل_ليكسير_ليكسير_ت_FLOAT` | `hcl.lexer.Lexer.t_FLOAT` | دالة |
| `هكل_ليكسير_ليكسير_ت_GE` | `hcl.lexer.Lexer.t_GE` | دالة |
| `هكل_ليكسير_ليكسير_ت_GT` | `hcl.lexer.Lexer.t_GT` | دالة |
| `هكل_ليكسير_ليكسير_ت_LE` | `hcl.lexer.Lexer.t_LE` | دالة |
| `هكل_ليكسير_ليكسير_ت_LT` | `hcl.lexer.Lexer.t_LT` | دالة |
| `هكل_ليكسير_ليكسير_ت_NE` | `hcl.lexer.Lexer.t_NE` | دالة |
| `هكل_ليكسير_ليكسير_ت_QMARK` | `hcl.lexer.Lexer.t_QMARK` | دالة |
| `هكل_ليكسير_ليكسير_ت_استيريسك_بيريود` | `hcl.lexer.Lexer.t_ASTERISK_PERIOD` | دالة |
| `هكل_ليكسير_ليكسير_ت_بيريود` | `hcl.lexer.Lexer.t_PERIOD` | دالة |
| `هكل_ليكسير_ليكسير_ت_تابيدهيريدوك` | `hcl.lexer.Lexer.t_tabbedheredoc` | دالة |
| `هكل_ليكسير_ليكسير_ت_تابيدهيريدوك_نص` | `hcl.lexer.Lexer.t_tabbedheredoc_STRING` | دالة |
| `هكل_ليكسير_ليكسير_ت_تابيدهيريدوك_يجنورينج` | `hcl.lexer.Lexer.t_tabbedheredoc_ignoring` | دالة |
| `هكل_ليكسير_ليكسير_ت_تابيدهيريدوك_يوف` | `hcl.lexer.Lexer.t_tabbedheredoc_eof` | دالة |
| `هكل_ليكسير_ليكسير_ت_خطأ` | `hcl.lexer.Lexer.t_error` | دالة |
| `هكل_ليكسير_ليكسير_ت_سترينجدولار_دونتكار` | `hcl.lexer.Lexer.t_stringdollar_dontcare` | دالة |
| `هكل_ليكسير_ليكسير_ت_سترينجدولار_ربراك` | `hcl.lexer.Lexer.t_stringdollar_rbrace` | دالة |
| `هكل_ليكسير_ليكسير_ت_سترينجدولار_لبراك` | `hcl.lexer.Lexer.t_stringdollar_lbrace` | دالة |
| `هكل_ليكسير_ليكسير_ت_سترينجدولار_يوف` | `hcl.lexer.Lexer.t_stringdollar_eof` | دالة |
| `هكل_ليكسير_ليكسير_ت_كومينت` | `hcl.lexer.Lexer.t_COMMENT` | دالة |
| `هكل_ليكسير_ليكسير_ت_مولتيكومينت` | `hcl.lexer.Lexer.t_MULTICOMMENT` | دالة |
| `هكل_ليكسير_ليكسير_ت_نص` | `hcl.lexer.Lexer.t_string` | دالة |
| `هكل_ليكسير_ليكسير_ت_نص_سترينجدولار` | `hcl.lexer.Lexer.t_string_stringdollar` | دالة |
| `هكل_ليكسير_ليكسير_ت_نص_نص` | `hcl.lexer.Lexer.t_string_STRING` | دالة |
| `هكل_ليكسير_ليكسير_ت_نص_يجنورينج` | `hcl.lexer.Lexer.t_string_ignoring` | دالة |
| `هكل_ليكسير_ليكسير_ت_نص_يسكابيدتشار` | `hcl.lexer.Lexer.t_string_escapedchar` | دالة |
| `هكل_ليكسير_ليكسير_ت_نص_يوف` | `hcl.lexer.Lexer.t_string_eof` | دالة |
| `هكل_ليكسير_ليكسير_ت_نيولين` | `hcl.lexer.Lexer.t_newline` | دالة |
| `هكل_ليكسير_ليكسير_ت_هيريدوك` | `hcl.lexer.Lexer.t_heredoc` | دالة |
| `هكل_ليكسير_ليكسير_ت_هيريدوك_نص` | `hcl.lexer.Lexer.t_heredoc_STRING` | دالة |
| `هكل_ليكسير_ليكسير_ت_هيريدوك_يجنورينج` | `hcl.lexer.Lexer.t_heredoc_ignoring` | دالة |
| `هكل_ليكسير_ليكسير_ت_هيريدوك_يوف` | `hcl.lexer.Lexer.t_heredoc_eof` | دالة |
| `هكل_ليكسير_ليكسير_ت_هيكسنومبير` | `hcl.lexer.Lexer.t_hexnumber` | دالة |
| `هكل_ليكسير_ليكسير_ت_يدينتيفير` | `hcl.lexer.Lexer.t_IDENTIFIER` | دالة |
| `هكل_ليكسير_ليكسير_ت_يمينوس` | `hcl.lexer.Lexer.t_EMINUS` | دالة |
| `هكل_ليكسير_ليكسير_ت_ينتنومبير` | `hcl.lexer.Lexer.t_intnumber` | دالة |
| `هكل_ليكسير_ليكسير_توكين` | `hcl.lexer.Lexer.token` | دالة |
| `هكل_ليكسير_ليكسير_ينبوت` | `hcl.lexer.Lexer.input` | دالة |
| `هكل_بارسير_DEBUG` | `hcl.parser.DEBUG` | ثابت |
| `هكل_بلي_ياك_ماكسينت` | `hcl.ply.yacc.MAXINT` | ثابت |
