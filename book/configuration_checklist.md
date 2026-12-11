# Configuration

Using configuration files allows us to separate functionality from settings. Configurations should be set in flat, machine-readable file formats such as YAML, JSON and TOML. This means you can alter the behaviour of your code without having to make code changes, resulting in fewer code changes and errors.

## Minimum standards

For pipelines that will be used more than once, key settings should be included in configuration files, particularly ones that change often. This is often helpful even more one-off projects, for example if you want to be able to test out different model parameters while developing your analysis.

Credentials and other secrets should be stored in secret files that are separate from the repository. This protects you from revealing this information by accident. Even if your code isn't open source, by using services such as GitHub or GitHub you are sending the contents of your repository to overseas servers and entrusting them with this sensitive data. Colleagues might also be able to access your repo if you are collaborating with others.

## Advanced techniques

For complex pipelines, you can use separate configuration files for different types of functionality. This can make your settings easier to manage when a single configuration file becomes too large or complex to work with.

## Additional information

For more information see the [configuration chapter](https://best-practice-and-impact.github.io/qa-of-code-guidance/configuration.html#basic-configuration). 