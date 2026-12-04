# Understanding the test suite

The pytest suite checks the generator in small pieces and then checks how those pieces work together. It does not need to contact Maven Central: tests use sample configuration and write generated POM files into temporary directories.

## How pytest runs the tests

Pytest discovers files named `test_*.py` in `tests/`, then runs functions whose names start with `test_`. Some tests are parameterized, which means pytest runs the same test with several inputs, such as different API and JDK combinations.

The tests use shared fixtures from `tests/conftest.py`. Pytest provides a fresh temporary directory for each test that requests `tmp_path`, so generated files do not overwrite the project's `output/pom.xml`.

## Run the tests

Activate the project virtual environment first. See [AGENTS.md](../AGENTS.md) for the activation command in PowerShell and Bash. Then run these commands in Bash:

```bash
# Run the full suite with each test name shown
python -m pytest tests/ -v

# Run the suite and create a coverage report
python -m pytest tests/ --cov=. --cov-report=html --cov-report=term-missing

# Run one test module
python -m pytest tests/test_config_loading.py -v

# Run tests whose names or descriptions match a keyword
python -m pytest tests/ -k "jdk" -v
```

The HTML coverage report is written to `htmlcov/index.html`. Coverage helps show which parts of the code the tests execute; a high percentage does not by itself prove every behavior is correct.

## Shared test fixtures

`tests/conftest.py` defines reusable setup that test functions can request by adding a fixture name as a parameter:

- `config_file` writes a small YAML configuration file in pytest's temporary area and returns its path.
- `test_config` returns the same kind of configuration as a Python dictionary, for tests that do not need to load a file.
- `output_dir` provides a path inside a temporary area for generated POM files.
- `template_dir` points to the project's `templates/` directory.

The sample configuration includes a few RTSDK-to-Maven version mappings, a `latest_version`, JDK-to-JavaFX mappings, the Maven namespace, and the transport API. It is intentionally small so tests can check known values.

## What each test module checks

| Test module | What it checks |
|---|---|
| `test_argument_parser.py` | The `--api`, `--version`, and `--jdkversion` options: their defaults, API/JDK choices, version text handling, and combinations. |
| `test_config_loading.py` | Reading YAML configuration, required keys, version and JDK/JavaFX mappings, namespace and transport values, and missing or invalid file paths. |
| `test_sdk_context.py` | The dictionary passed to the template, including version resolution and fallback, JDK/JavaFX mapping, API-specific JUnit scope, and artifact ID. |
| `test_template_rendering.py` | Rendering a POM to disk, creating its output directory, producing parseable XML, and including the expected API, JDK, JavaFX, and dependency values. |
| `test_integration.py` | Several generator functions working together for EMA and ETA, multiple configurations and outputs, fallback behavior, and the real YAML config. The real-config case is skipped if that file is unavailable. |

## How the integration tests fit in

The integration tests follow the generator's main path: load configuration, parse example arguments, build the SDK context, render the template, and inspect the resulting POM. They call these functions directly rather than starting a separate command-line process.

For example, an integration test can check that an EMA configuration produces a file that parses as XML and contains the expected artifact ID, compiler version, and JavaFX version. Other tests check ETA-specific dependencies, invalid-version fallback, and that different runs produce different files.
