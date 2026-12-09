.. container:: sticky-sidebar

  ≡ dohSettings Setting

  * `Permissions`_
  * `Examples`_
  * `Functions`_
  * `Events`_
  * `Types`_

  .. include:: /_includes/developer-resources.rst

===================
dohSettings Setting
===================

.. role:: permission

.. role:: value

.. role:: code

.. role:: small

.. _dns.doh^settings:

Configures DNS over HTTPS (DoH). This setting's value is an object of type :ref:`dns.^do^h^config`. Setting it requires the "proxy" permission and private browsing access.

.. rst-class:: api-main-section

Permissions
===========

The following permissions influence the behavior of the API. Depending on which permissions are requested, additional methods might be available, or certain data may be included in responses.

.. hint::

   Request permissions only when needed. Unnecessary requests may result in rejection during ATN review.

.. _dns.doh^settings.permission.dns:

.. api-member::
   :name: :permission:`dns`
   :refid: dns-doh-settings-permission-dns
   :refname: dns

   Grant access to some or all methods of the dns API.

.. rst-class:: api-permission-info

.. note::

   The permission :permission:`dns` is required to use ``messenger.dns.dohSettings.*``.

.. rst-class:: api-main-section

Examples
========

To read the :value:`dohSettings` setting:

.. code-block:: javascript

   let { value } = await messenger.dns.dohSettings.get({});

To update the :value:`dohSettings` setting:

.. code-block:: javascript

   await messenger.dns.dohSettings.set({ value: <newValue> });

To clear the :value:`dohSettings` setting and restore the default value:

.. code-block:: javascript

   await messenger.dns.dohSettings.clear({});

.. rst-class:: api-main-section

Functions
=========

.. _dns.doh^settings.clear:

clear(details)
--------------

.. api-section-annotation-hack:: 

Clears the setting, restoring any default value.

.. api-header::
   :label: Parameters

   .. _dns.doh^settings.clear.details:

   .. api-member::
      :name: ``details``
      :refid: dns-doh-settings-clear-details
      :refname: details
      :type: (object)

      Which setting to clear.

      .. _dns.doh^settings.clear.details.scope:

      .. api-member::
         :name: [``scope``]
         :refid: dns-doh-settings-clear-details-scope
         :refname: scope
         :type: (:ref:`dns.doh^settings.^setting^scope`, optional)

         Where to clear the setting (default: regular).

.. api-header::
   :label: Return type (`Promise`_)

   .. _dns.doh^settings.clear.returns:

   .. api-member::
      :refid: dns-doh-settings-clear-returns
      :refname: _returns
      :type: boolean

      True if the setting was cleared, false otherwise.

   .. _Promise: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise

.. api-header::
   :label: Required permissions

   - :permission:`dns`

.. _dns.doh^settings.get:

get(details)
------------

.. api-section-annotation-hack:: 

Gets the value of a setting.

.. api-header::
   :label: Parameters

   .. _dns.doh^settings.get.details:

   .. api-member::
      :name: ``details``
      :refid: dns-doh-settings-get-details
      :refname: details
      :type: (object)

      Which setting to consider.

      .. _dns.doh^settings.get.details.incognito:

      .. api-member::
         :name: [``incognito``]
         :refid: dns-doh-settings-get-details-incognito
         :refname: incognito
         :type: (boolean, optional)

         Whether to return the value that applies to the incognito session (default false).

.. api-header::
   :label: Return type (`Promise`_)

   .. _dns.doh^settings.get.returns:

   .. api-member::
      :refid: dns-doh-settings-get-returns
      :refname: _returns
      :type: object

      Details of the currently effective value.

      .. _dns.doh^settings.get.returns.level^of^control:

      .. api-member::
         :name: ``levelOfControl``
         :refid: dns-doh-settings-get-returns-level-of-control
         :refname: levelOfControl
         :type: (:ref:`dns.doh^settings.^level^of^control`)

         The level of control of the setting.

      .. _dns.doh^settings.get.returns.value:

      .. api-member::
         :name: ``value``
         :refid: dns-doh-settings-get-returns-value
         :refname: value
         :type: (any)

         The value of the setting.

      .. _dns.doh^settings.get.returns.incognito^specific:

      .. api-member::
         :name: [``incognitoSpecific``]
         :refid: dns-doh-settings-get-returns-incognito-specific
         :refname: incognitoSpecific
         :type: (boolean, optional)

         Whether the effective value is specific to the incognito session. This property will *only* be present if the :value:`incognito` property in the :value:`details` parameter of :code:`get()` was true.

   .. _Promise: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise

.. api-header::
   :label: Required permissions

   - :permission:`dns`

.. _dns.doh^settings.set:

set(details)
------------

.. api-section-annotation-hack:: 

Sets the value of a setting.

.. api-header::
   :label: Parameters

   .. _dns.doh^settings.set.details:

   .. api-member::
      :name: ``details``
      :refid: dns-doh-settings-set-details
      :refname: details
      :type: (object)

      Which setting to change.

      .. _dns.doh^settings.set.details.value:

      .. api-member::
         :name: ``value``
         :refid: dns-doh-settings-set-details-value
         :refname: value
         :type: (any)

         The value of the setting.  Note that every setting has a specific value type, which is described together with the setting. An extension should *not* set a value of a different type.

      .. _dns.doh^settings.set.details.scope:

      .. api-member::
         :name: [``scope``]
         :refid: dns-doh-settings-set-details-scope
         :refname: scope
         :type: (:ref:`dns.doh^settings.^setting^scope`, optional)

         Where to set the setting (default: regular).

.. api-header::
   :label: Return type (`Promise`_)

   .. _dns.doh^settings.set.returns:

   .. api-member::
      :refid: dns-doh-settings-set-returns
      :refname: _returns
      :type: boolean

      True if the setting was modified, false otherwise.

   .. _Promise: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise

.. api-header::
   :label: Required permissions

   - :permission:`dns`

.. rst-class:: api-main-section

Events
======

.. _dns.doh^settings.on^change:

onChange
--------

.. api-section-annotation-hack:: 

Fired after the setting changes.

.. api-header::
   :label: Parameters for onChange.addListener(listener)

   .. _dns.doh^settings.on^change.listener(details):

   .. api-member::
      :name: ``listener(details)``
      :refid: dns-doh-settings-on-change-listener-details
      :refname: listener(details)

      A function that will be called when this event occurs.

.. api-header::
   :label: Parameters passed to the listener function

   .. _dns.doh^settings.on^change.details:

   .. api-member::
      :name: ``details``
      :refid: dns-doh-settings-on-change-details
      :refname: details
      :type: (object)

      .. _dns.doh^settings.on^change.details.level^of^control:

      .. api-member::
         :name: ``levelOfControl``
         :refid: dns-doh-settings-on-change-details-level-of-control
         :refname: levelOfControl
         :type: (:ref:`dns.doh^settings.^level^of^control`)

         The level of control of the setting.

      .. _dns.doh^settings.on^change.details.value:

      .. api-member::
         :name: ``value``
         :refid: dns-doh-settings-on-change-details-value
         :refname: value
         :type: (any)

         The value of the setting after the change.

      .. _dns.doh^settings.on^change.details.incognito^specific:

      .. api-member::
         :name: [``incognitoSpecific``]
         :refid: dns-doh-settings-on-change-details-incognito-specific
         :refname: incognitoSpecific
         :type: (boolean, optional)

         Whether the value that has changed is specific to the incognito session. This property will *only* be present if the user has enabled the extension in incognito mode.

.. api-header::
   :label: Required permissions

   - :permission:`dns`

.. rst-class:: api-main-section

Types
=====

.. _dns.doh^settings.^level^of^control:

LevelOfControl
--------------

.. api-section-annotation-hack:: 

One of

 * :value:`not_controllable`: cannot be controlled by any extension

 * :value:`controlled_by_other_extensions`: controlled by extensions with higher precedence

 * :value:`controllable_by_this_extension`: can be controlled by this extension

 * :value:`controlled_by_this_extension`: controlled by this extension

.. api-header::
   :label: `string`

   .. container:: api-member-node

      .. container:: api-member-description-only

         Supported values:

         .. _dns.doh^settings.^level^of^control.controllable_by_this_extension:

         .. api-member::
            :name: :value:`controllable_by_this_extension`
            :refid: dns-doh-settings-level-of-control-controllable-by-this-extension
            :refname: controllable_by_this_extension

         .. _dns.doh^settings.^level^of^control.controlled_by_other_extensions:

         .. api-member::
            :name: :value:`controlled_by_other_extensions`
            :refid: dns-doh-settings-level-of-control-controlled-by-other-extensions
            :refname: controlled_by_other_extensions

         .. _dns.doh^settings.^level^of^control.controlled_by_this_extension:

         .. api-member::
            :name: :value:`controlled_by_this_extension`
            :refid: dns-doh-settings-level-of-control-controlled-by-this-extension
            :refname: controlled_by_this_extension

         .. _dns.doh^settings.^level^of^control.not_controllable:

         .. api-member::
            :name: :value:`not_controllable`
            :refid: dns-doh-settings-level-of-control-not-controllable
            :refname: not_controllable

.. _dns.doh^settings.^setting^scope:

SettingScope
------------

.. api-section-annotation-hack:: 

The scope of the Setting. One of

 * :value:`regular`: setting for the regular profile (which is inherited by the incognito profile if not overridden elsewhere),

 * :value:`regular_only`: setting for the regular profile only (not inherited by the incognito profile),

 * :value:`incognito_persistent`: setting for the incognito profile that survives browser restarts (overrides regular preferences),

 * :value:`incognito_session_only`: setting for the incognito profile that can only be set during an incognito session and is deleted when the incognito session ends (overrides regular and incognito_persistent preferences). Only :value:`regular` is supported by Thunderbird at this time.

.. api-header::
   :label: `string`

   .. container:: api-member-node

      .. container:: api-member-description-only

         Supported values:

         .. _dns.doh^settings.^setting^scope.incognito_persistent:

         .. api-member::
            :name: :value:`incognito_persistent`
            :refid: dns-doh-settings-setting-scope-incognito-persistent
            :refname: incognito_persistent

         .. _dns.doh^settings.^setting^scope.incognito_session_only:

         .. api-member::
            :name: :value:`incognito_session_only`
            :refid: dns-doh-settings-setting-scope-incognito-session-only
            :refname: incognito_session_only

         .. _dns.doh^settings.^setting^scope.regular:

         .. api-member::
            :name: :value:`regular`
            :refid: dns-doh-settings-setting-scope-regular
            :refname: regular

         .. _dns.doh^settings.^setting^scope.regular_only:

         .. api-member::
            :name: :value:`regular_only`
            :refid: dns-doh-settings-setting-scope-regular-only
            :refname: regular_only
