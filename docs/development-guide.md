# How `maven_pom_generator.py` works

This guide follows the generator from the moment you run it to the moment it writes `output/pom.xml`. The Python script does not build the Java project; it prepares a Maven `pom.xml` for an RTSDK Java EMA or ETA example.

## The short version

```text
Read the YAML settings
        ↓
Read and validate command-line options
        ↓
Resolve the RTSDK version and build template data
        ↓
Render the Jinja2 template
        ↓
Write output/pom.xml
```

For example:

```bash
python maven_pom_generator.py --api EMA --version 2.4.0 --jdkversion 17
```

This asks the script to generate an EMA POM using RTSDK version `2.4.0` and JDK 17. The current configuration maps RTSDK `2.4.0` to Maven artifact version `3.10.0.1` and JDK 17 to JavaFX `21.0.11`.

## Step-by-step execution

### 1. Python calls `main()`

At the bottom of the file, the `if __name__ == '__main__'` check calls `main()` when you run the script directly. This keeps the generator from starting automatically when another Python file imports its functions.

### 2. `Config` provides the file locations

`Config` holds the default paths used by the program:

- `config/rtsdk_versions.yaml` contains version and compatibility settings.
- `templates/` contains the Jinja2 template.
- `output/pom.xml` is the generated file.

These are relative paths, so the script expects to be run from the project directory.

### 3. `load_config()` reads the YAML file

`main()` calls `load_config()` with the config path. The function opens the file as UTF-8 and uses PyYAML to turn its contents into a Python dictionary.

The YAML file is the source for:

- RTSDK version to Maven artifact version mappings.
- The latest RTSDK version, used as the default and as a fallback.
- Supported JDK versions and their matching JavaFX versions.
- Shared Maven namespace and transport API values.

### 4. `setup_argument_parser()` defines the command-line options

The parser uses the loaded configuration to determine which JDK versions are accepted. It defines these options:

| Option | Default | Purpose |
|---|---|---|
| `--api` | `EMA` | Select `EMA` or `ETA`. |
| `--version` | The configured latest RTSDK version | Choose the RTSDK version to generate for. |
| `--jdkversion` | `17` | Choose a supported JDK version. |

The API and JDK options are validated by `argparse`. An unsupported value prints a usage error and stops the command. The version option accepts text; if the version is not in the YAML mapping, the generator falls back to the configured latest version.

### 5. `build_sdk_context()` prepares values for the template

After parsing the arguments, `main()` passes the selected API, RTSDK version, JDK version, and YAML dictionary to `build_sdk_context()`.

This function:

1. Looks up the requested RTSDK version in `rtsdk_versions`.
2. Uses the latest configured version if the request is not found.
3. Looks up the JavaFX version for the selected JDK.
4. Chooses JUnit's Maven scope: `test` for EMA and `compile` for ETA.
5. Collects the selected values, namespace, transport API, and artifact ID into a dictionary.

The dictionary is called `sdk_context` in `main()`. For the example command above, it includes the EMA selection, Maven version `3.10.0.1`, JDK `17`, JavaFX `21.0.11`, and artifact ID `EMA_3.10.0.1`.

### 6. `render_and_write_pom()` fills in the template

`main()` passes the template directory, output path, and `sdk_context` to `render_and_write_pom()`.

The function loads `rtsdk_maven_pom_xml.txt` from the template directory and uses Jinja2 to replace placeholders with the context values. The template also uses the API selection to choose the right dependencies and example main class:

- **EMA** includes the EMA dependency and JavaFX dependencies. Its JUnit dependency uses test scope.
- **ETA** includes Mockito and ETA ValueAdd Cache and ANSI dependencies. Its JUnit dependency uses compile scope.

Both variants include the Maven assembly plugin configuration.

### 7. The generated POM is saved

Before writing, `render_and_write_pom()` creates the output directory if it does not exist. It then writes the rendered text as UTF-8 to `output/pom.xml` and prints the generated file path. Running the command again writes the output file again.

## How errors are reported

`main()` catches several expected errors and prints a readable message:

- Missing config file: reports that the config file could not be found.
- Invalid text encoding: reports that the config file must be UTF-8.
- Missing template: reports that the Jinja2 template could not be found.
- Missing required config value: reports the missing key.

Invalid API or JDK choices are handled by `argparse` before generation continues. An unknown RTSDK version is different: it does not stop the program; it uses the configured latest version instead.
