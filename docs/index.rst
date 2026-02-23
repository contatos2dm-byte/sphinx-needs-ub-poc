.. Sphinx Needs UB PoC documentation master file, created by
   sphinx-quickstart on Mon Feb 23 18:32:46 2026.
   You can adapt this file completely to your liking, but it should at least
   contain the root `toctree` directive.

Welcome to Sphinx Needs UB PoC's documentation!
=================================================

.. toctree::
   :maxdepth: 2
   :caption: Contents:

   requirements


Indices and tables
==================

* :ref:`genindex`
* :ref:`modindex`
* :ref:`search`

Requisitos do Sistema
----------------------

.. req:: O sistema deve manter o veículo centralizado
   :id: REQ_LKA_001
   :status: open
   :links: TEST_LKA_001

   O sistema deve aplicar correções suaves na direção.

.. test:: Teste de centralização em pista reta
   :id: TEST_LKA_001
   :status: open

   Validar que o desvio lateral é inferior a 10cm.

Tabela de Rastreabilidade
--------------------------

.. needtable::
   :columns: id, title, status, links
