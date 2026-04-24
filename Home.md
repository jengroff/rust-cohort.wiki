# Performance-impacting changes in Rust JSON parser


> Five themes account for essentially all of the delta: baseline instrumentation, allocation hygiene, single-pass streaming, a direct Rust→Python builder, and benchmark methodology. 