# Intro

My storybook setup was totally inspired by this article: https://sophieau.com/article/react-native-storybook da @ SophieAu

The storybook is necessary as a visual documentation of project components. Whenever working with more developers on a project, there is confusion as to what components we have, their properties, why they were created.

The storybook also facilitates the entry of new devs into the project, reducing the initial friction to learn about the project.

# Organization


So far I have created the stories within the folder for each component. Thus creating decoupled components, where if I need to copy this folder to another project, it already has everything it needs, including its doc.

I think mdx files, or even the creation of a centralized folder for stories is better when we have a project (lib) only for the components, that is, we do not have the global components together, we have already versioned our components elsewhere, this together with tests , a URL page, a possible design system, takes it to another level


In order to easily call the files inside the components folder and also to expand the import dynamics in the near future, I used the module https://www.npmjs.com/package/react-native-storybook-loader