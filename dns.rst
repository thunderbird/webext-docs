.. container:: sticky-sidebar

  ≡ dns API

  * `Permissions`_
  * `Functions`_
  * `Types`_
  * `Settings`_

  .. include:: /_includes/developer-resources.rst

=======
dns API
=======

.. role:: permission

.. role:: value

.. role:: code

.. role:: small

.. hint::

   The dns API is inherited from Firefox, and its primary documentation is maintained by Mozilla at `MDN <https://developer.mozilla.org/docs/Mozilla/Add-ons/WebExtensions/API/dns>`__. Thunderbird implements only the subset of functions, events, and types listed here. The MDN pages may provide further details and examples, but they may also reference features that are not supported in Thunderbird.

Asynchronous DNS API

.. rst-class:: api-main-section

Permissions
===========

The following permissions influence the behavior of the API. Depending on which permissions are requested, additional methods might be available, or certain data may be included in responses.

.. hint::

   Request permissions only when needed. Unnecessary requests may result in rejection during ATN review.

.. _dns.permission.dns:

.. api-member::
   :name: :permission:`dns`
   :refid: dns-permission-dns
   :refname: dns

   Grant access to some or all methods of the dns API.

.. rst-class:: api-permission-info

.. note::

   The permission :permission:`dns` is required to use ``messenger.dns.*``.

.. rst-class:: api-main-section

Functions
=========

.. _dns.resolve:

resolve(hostname, [flags])
--------------------------

.. api-section-annotation-hack:: -- [Added in TB 60]

Resolves a hostname to a DNS record.

.. api-header::
   :label: Parameters

   .. _dns.resolve.hostname:

   .. api-member::
      :name: ``hostname``
      :refid: dns-resolve-hostname
      :refname: hostname
      :type: (string)

   .. _dns.resolve.flags:

   .. api-member::
      :name: [``flags``]
      :refid: dns-resolve-flags
      :refname: flags
      :type: (:ref:`dns.^resolve^flags`, optional)

.. api-header::
   :label: Return type (`Promise`_)

   .. _dns.resolve.returns:

   .. api-member::
      :refid: dns-resolve-returns
      :refname: _returns
      :type: :ref:`dns.^d^n^s^record`

      The DNS record for the hostname.

   .. _Promise: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise

.. api-header::
   :label: Required permissions

   - :permission:`dns`

.. rst-class:: api-main-section

Types
=====

.. _dns.^d^n^s^record:

DNSRecord
---------

.. api-section-annotation-hack:: 

An object encapsulating a DNS Record.

.. api-header::
   :label: object

   .. _dns.^d^n^s^record.addresses:

   .. api-member::
      :name: ``addresses``
      :refid: dns-d-n-s-record-addresses
      :refname: addresses
      :type: (array of string)

   .. _dns.^d^n^s^record.is^t^r^r:

   .. api-member::
      :name: ``isTRR``
      :refid: dns-d-n-s-record-is-t-r-r
      :refname: isTRR
      :type: (boolean)

      Record retreived with TRR.

   .. _dns.^d^n^s^record.canonical^name:

   .. api-member::
      :name: [``canonicalName``]
      :refid: dns-d-n-s-record-canonical-name
      :refname: canonicalName
      :type: (string, optional)

      The canonical hostname for this record.  this value is empty if the record was not fetched with the 'canonical_name' flag.

.. _dns.^do^h^config:

DoHConfig
---------

.. api-section-annotation-hack:: 

An object which describes DNS over HTTPS settings. Properties that are not specified are reset to their default value.

.. api-header::
   :label: object

   .. _dns.^do^h^config.bootstrap^address:

   .. api-member::
      :name: [``bootstrapAddress``]
      :refid: dns-do-h-config-bootstrap-address
      :refname: bootstrapAddress
      :type: (string, optional)

      An IPv4 or IPv6 address of the DoH server, used instead of resolving the hostname of :code:`url` with the native resolver. Only allowed in :code:`doh-first` and :code:`doh-only` modes.

   .. _dns.^do^h^config.excluded^domains:

   .. api-member::
      :name: [``excludedDomains``]
      :refid: dns-do-h-config-excluded-domains
      :refname: excludedDomains
      :type: (array of string, optional)

      Domains, including their subdomains, that are always resolved with the native resolver.

   .. _dns.^do^h^config.mode:

   .. api-member::
      :name: [``mode``]
      :refid: dns-do-h-config-mode
      :refname: mode
      :type: (`string`, optional)

      The DNS resolution mode. :code:`default` lets Thunderbird decide, :code:`off` disables DoH, :code:`doh-first` uses DoH and falls back to the native resolver if DoH fails, :code:`doh-only` only uses DoH.

      Supported values:

      .. _dns.^do^h^config.mode.default:

      .. api-member::
         :name: :value:`default`
         :refid: dns-do-h-config-mode-default
         :refname: default

      .. _dns.^do^h^config.mode.doh-first:

      .. api-member::
         :name: :value:`doh-first`
         :refid: dns-do-h-config-mode-doh-first
         :refname: doh-first

      .. _dns.^do^h^config.mode.doh-only:

      .. api-member::
         :name: :value:`doh-only`
         :refid: dns-do-h-config-mode-doh-only
         :refname: doh-only

      .. _dns.^do^h^config.mode.off:

      .. api-member::
         :name: :value:`off`
         :refid: dns-do-h-config-mode-off
         :refname: off

   .. _dns.^do^h^config.url:

   .. api-member::
      :name: [``url``]
      :refid: dns-do-h-config-url
      :refname: url
      :type: (string, optional)

      The https URL of the DoH server. An empty string means the Thunderbird default DoH server. Only allowed in :code:`doh-first` and :code:`doh-only` modes.

.. _dns.^resolve^flags:

ResolveFlags
------------

.. api-section-annotation-hack:: 

.. api-header::
   :label: array of `string`

   .. container:: api-member-node

      .. container:: api-member-description-only

         Supported values:

         .. api-member::
            :name: :value:`allow_name_collisions`
            :refname: allow_name_collisions

         .. api-member::
            :name: :value:`bypass_cache`
            :refname: bypass_cache

         .. api-member::
            :name: :value:`canonical_name`
            :refname: canonical_name

         .. api-member::
            :name: :value:`disable_ipv4`
            :refname: disable_ipv4

         .. api-member::
            :name: :value:`disable_ipv6`
            :refname: disable_ipv6

         .. api-member::
            :name: :value:`disable_trr`
            :refname: disable_trr

         .. api-member::
            :name: :value:`offline`
            :refname: offline

         .. api-member::
            :name: :value:`priority_low`
            :refname: priority_low

         .. api-member::
            :name: :value:`priority_medium`
            :refname: priority_medium

         .. api-member::
            :name: :value:`speculate`
            :refname: speculate

.. rst-class:: api-main-section

Settings
========

.. toctree::
  :hidden:

  dohSettings <dns.dohSettings>

.. raw:: html

   <section class="setting-prop-header-section write">
   <div class="setting-prop-header">
     <span class="setting-prop-label">write</span>
     <a href="dns.dohSettings.html">dohSettings</a>
   </div>

.. api-section-annotation-hack:: 

Configures DNS over HTTPS (DoH). This setting's value is an object of type :ref:`dns.^do^h^config`. Setting it requires the "proxy" permission and private browsing access.

.. raw:: html

   </section>
