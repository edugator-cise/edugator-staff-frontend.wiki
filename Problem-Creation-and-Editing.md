# Metadata
- Todo: Tanner

# Problem Editor
The problem editor allows instructors to create problem descriptions with markdown. The monaco editor is used to provide syntax highlighting. The markdown previewer is done using react-markdown and remark-gfm.

# Code Editor
- Todo: Tanner

# Server Config
- Todo: Tanner

# Test Editor
The test case creator allows you to designated the input and expected output for test cases. Test cases can have hints.
Test cases have one of the following visibilities:
1. Input and output visible
2. Input visible, output hidden
3. Input and output hidden

The first test case is required to have input and output visible, because it is used on the student side to auto-populate the run code input.

The test case editor form is created using Formik and is an array of fields. The components come from Material UI.