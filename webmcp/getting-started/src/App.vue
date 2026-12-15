<template>
  <div id="app">
    <ejs-documenteditorcontainer
      ref="container"
      :serviceUrl="serviceUrl"
      :height="height"
      :width="width"
      :enableToolbar="true"
      toolbarMode="Ribbon"
      :created="created">
    </ejs-documenteditorcontainer>
  </div>
</template>

<script setup>
import { provide, ref } from 'vue';
import {
  DocumentEditorContainerComponent as EjsDocumenteditorcontainer,
  Toolbar,
  Ribbon
} from '@syncfusion/ej2-vue-documenteditor';
import { WebMcp, DocumentEditorWebMcp } from '@syncfusion/ej2-webmcp';
WebMcp.Inject(DocumentEditorWebMcp);
// Tools that change or export the document need user approval on browser WebMCP; without onApprove they are hidden.
WebMcp.configure({
  onApprove: (request) => window.confirm(`Allow the AI to run "${request.tool}"?`)
});
const container = ref(null);

const serviceUrl =
  'https://document.syncfusion.com/web-services/docx-editor/api/documenteditor/';

const height = '590px';
const width = '100%';

provide('DocumentEditorContainer', [Toolbar, Ribbon]);

const created = () => {
  const documentEditorContainer = container.value.ej2Instances;

  WebMcp.register(documentEditorContainer.documentEditor, { name: 'container', allowRawDataRead: true, enabledTools: DocumentEditorWebMcp.catalog(documentEditorContainer.documentEditor).map(t => t.name) });

  // Set document name
  documentEditorContainer.documentEditor.documentName = 'WebMCP Tool Demo';

  // Update document title
  document.title = 'WebMCP Tool Demo - DocumentEditorContainer';
};

</script>
<style>
@import "../node_modules/@syncfusion/ej2-tailwind3-theme/styles/document-editor/index.css";
@import "../node_modules/@syncfusion/ej2-tailwind3-theme/styles/document-editor-container/index.css";
</style>
