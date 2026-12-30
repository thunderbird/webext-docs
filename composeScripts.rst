.. container:: sticky-sidebar

  ≡ composeScripts API

  * `Manifest file properties`_
  * `Types`_

  .. include:: /_includes/developer-resources.rst

==================
composeScripts API
==================

.. role:: permission

.. role:: value

.. role:: code

.. role:: small

.. rst-class:: api-main-section

Manifest file properties
========================

.. _compose^scripts.compose_scripts:

.. api-member::
   :name: [``compose_scripts``]
   :refid: compose-scripts-compose-scripts
   :refname: compose_scripts
   :type: (array of :ref:`compose^scripts.^compose^script`, optional)
   :annotation: -- [Added in TB 164]

   Scripts and CSS to inject into compose windows.

.. rst-class:: api-main-section

Types
=====

.. _compose^scripts.^compose^script:

ComposeScript
-------------

.. api-section-annotation-hack:: -- [Added in TB 164]

A script and/or CSS to inject into compose windows via the manifest.

.. note::

   The :value:`run_at` option is not supported for compose scripts, because the compose editor does not load content in the same way as a regular web page.

.. api-header::
   :label: object

   .. _compose^scripts.^compose^script.css:

   .. api-member::
      :name: [``css``]
      :refid: compose-scripts-compose-script-css
      :refname: css
      :type: (array of :ref:`compose^scripts.^extension^u^r^l`, optional)

      The list of CSS files to inject.

   .. _compose^scripts.^compose^script.js:

   .. api-member::
      :name: [``js``]
      :refid: compose-scripts-compose-script-js
      :refname: js
      :type: (array of :ref:`compose^scripts.^extension^u^r^l`, optional)

      The list of JavaScript files to inject.

.. _compose^scripts.^extension^u^r^l:

ExtensionURL
------------

.. api-section-annotation-hack:: 

A path relative to the root of the extension.

.. api-header::
   :label: string
