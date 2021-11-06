Datasources provide the backbone to consume remote APIs and render to an experience for visitors.

![Intro](https://smeskey-github-prod.s3.amazonaws.com/projects/druid/github/datasource_intro_screen.png)

There are several types of datasources provided by the platform core. Those various core level datasources will be discussed in detail in this document.

## Data

The most simple datasource is the Data datasource.

![DataIntro](https://smeskey-github-prod.s3.amazonaws.com/projects/druid/github/datasource_data_picker.png)

The datasource module provides this datasource to easily copy and paste a JSON array of data.

![DataEditor](https://smeskey-github-prod.s3.amazonaws.com/projects/druid/github/data_datasource_form.png)

Items in a datasource can be displayed using none datasource content panes. The example provided here will use a snippet.

![SnippetSelect](https://smeskey-github-prod.s3.amazonaws.com/projects/druid/github/datasource_snippet_picker.png) 

Snippet is created with a title token. Once wired to the datasource in the following steps when rendered the datasource will be looped through and the snippet defined here will be rendered for each item in the datasource. However, before that can be done there are a few more steps.

![MarkdownSnippet](https://smeskey-github-prod.s3.amazonaws.com/projects/druid/github/datasource_data_snippet_content.png)
#

For a pane to be findable to bind to a datasource it must be named. Clicking on the three vertical dots to the left of the pane content type will reveal a menu with an option for props. When props is clicked a dialog will pop open allowing users to define properties for the name. Among those properties are name and title. Fill in a name and title for the panes as shown below. In theory the datasource doesn't require a title or name but it can make things easier to find when panel pages become more complex naming panes of all type something meaningful.

![PaneNaming](https://smeskey-github-prod.s3.amazonaws.com/projects/druid/github/data_datasource_partial.png)
#

After naming the snippet pane the three vertical dots inside the datasource pane can be clicked to reveal a menu with an edit button. When the edit button is clicked the datasource settings can be modified. These settings include the bindings. All datasources will have an options to add bindings since that is what enables the datasource to be associated with other panes for rendering or chaining. Currently the focus is on rendering but datasouces can also be chained together to transform and massage data client-side. This will be discussed later in the document.

![AddBinding](https://smeskey-github-prod.s3.amazonaws.com/projects/druid/github/datasource_add_binding.png)
