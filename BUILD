load("@contrib_rules_jvm//java:defs.bzl", "JUNIT5_DEPS", "java_test_suite")
load("@rules_jvm_external//:defs.bzl", "artifact")

java_library(
    name = "junit-jupiter-starter-bazel",
    srcs = glob(["src/main/java/**/*.java"]),
)

java_test_suite(
    name = "junit-jupiter-starter-bazel-tests",
    size = "small",
    srcs = glob(["src/test/java/**/*.java"]),
    # Used when fuzzing with `bazel run`.
    data = [
        ":generated_corpus_base",
        # Provide the inputs directory when fuzzing---all findings will be written here.
        ":inputs_base",
    ],
    env = {
        # Also use the generated corpus directory when regression testing.
        "JAZZER_COVERAGE": "1",
    },
    # Resources to be bundled into the test Jar. Only used when regression testing with Jazzer.
    resources = glob(
        [
            # Bundle the input directories (crash files) and other resources into the Jar when regression testing.
            "src/test/resources/**",
            # Bundle the generated corpus directory into the Jar when regression testing.
            ".cifuzz-corpus/**",
        ],
        allow_empty = True,
    ),
    runner = "junit5",
    test_suffixes = ["Tests.java"],
    runtime_deps = JUNIT5_DEPS,
    deps = [
        ":junit-jupiter-starter-bazel",
        artifact("org.junit.jupiter:junit-jupiter-api"),
        artifact("org.junit.jupiter:junit-jupiter-params"),
        artifact("com.code-intelligence:jazzer-junit"),
    ],
)

filegroup(
    name = "generated_corpus_base",
    srcs = [".cifuzz-corpus"],
    visibility = ["//visibility:public"],
)

filegroup(
    name = "inputs_base",
    srcs = ["src/test/resources"],
    visibility = ["//visibility:public"],
)
