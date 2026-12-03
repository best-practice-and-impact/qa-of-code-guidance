# Data Management

Quality assurance of an analytical pipeline should cover more than the code and final outputs. Good analysis also depends on well-managed data throughout its lifecycle. Inadequacies in how you store, structure, and document your data, as well as how access to your data is controlled, can introduce errors even when the analytical code itself is doing what it is supposed to.

You should therefore check that your data management practices are robust and reproducible. Doing this helps ensure that data is consistent, traceable, understandable, and reproducible, giving greater confidence that your analysis will produce reliable results.


## Minimum standards

### Your published outputs should meet [accessibility regulations](https://analysisfunction.civilservice.gov.uk/area_of_work/accessibility/).

When preparing outputs for publication, you should ensure accessibility is considered from the outset and that the final output meets relevant accessibility requirements. This helps remove unnecessary barriers, supports users of assistive technologies, and ensures published statistics are accessible and understandable to as many people as possible.

### Use an agreed data model

You should use an agreed data model to define and validate the expected structure of your data. Data models provide a reference point for checking all aspects of your data, which will make it easier to spot inconsistencies and errors before they affect your pipeline or analytical outputs.

## Advanced standards

### Version control your data

You should use version control to manage and track changes to your data. Just like with code, version control can provide an auditable history of changes, support review and collaboration, and allow earlier versions to be restored. You can manually version control your data, or use specific version control software. Note that whilst Git is suitable for version controlling your code, it is **not** suitable for data version control.

### Document your data

You should document your data throughout its lifecycle. Documentation should include where your data has come from, how it is structured, what variables it contains and what they mean, any transformations that happen to your data, and known limitations. This can be done by maintaining data dictionaries, metadata, and processing documentation. These all make it easier for others to understand and use your data correctly, which reduces the risk of misinterpretation and errors.

### Use a cloud based platform

Where possible, you should use an approved cloud-based platform to provide a controlled environment for managing your data. Cloud platforms can provide role-based access controls, audit logs, backup and recovery, and centralised storage. These help to protect your data, manage any changes, and avoid uncontrolled local copies. This reduces the risk of data loss, unauthorised changes, and version inconsistencies, making your data easier to quality assure.