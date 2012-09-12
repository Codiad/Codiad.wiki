## Summary:

The `project` object controls all aspects of projects on the system

## Methods:

**load_current**

    project.load_current()

Accesses the users session and loads currently active project

**open**

    project.open({path})

Opens project based on path (from workspace/)

** list **

    project.list()

Opens project manager dialog and lists all projects

** create **

    project.create()

Opens the New Project dialog and handles response

** delete **

    project.delete({name},{path})

Opens the Project Delete dialog and handles response