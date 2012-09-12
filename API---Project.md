## Summary:

Projects are the core containers for all files and folders and are created at the root level of the `workspace` directory. The `project` object is used to interact with the projects on the system.

## Methods:

**load_current**

    project.load_current()

Accesses the users session and loads currently active project

**open**

    project.open({path})

Opens project based on path (from workspace/)

**list**

    project.list()

Opens project manager dialog and lists all projects

**create**

    project.create()

Opens the New Project dialog and handles response

**delete**

    project.delete({name},{path})

Opens the Project Delete dialog and handles response