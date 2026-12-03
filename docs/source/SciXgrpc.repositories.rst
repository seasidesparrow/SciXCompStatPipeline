.. SciXCompStatPipeline documentation master file
   adapted from SciXTemplatePipeline, created by
   sphinx-quickstart on Tue May  2 15:24:55 2023.
   You can adapt this file completely to your liking, but it should at least
   contain the root `toctree` directive.

The gRPC Backend
====================================


.. image:: https://github.com/adsabs/SciXCompStatPipeline/actions/workflows/python_actions.yml/badge.svg
   :target: https://github.com/adsabs/SciXCompStatPipeline/actions/workflows/python_actions.yml
   :alt: Python CI actions

.. image:: https://coveralls.io/repos/github/adsabs/SciXCompStatPipeline/badge.svg?branch=main
   :target: https://coveralls.io/github/adsabs/SciXCompStatPipeline?branch=main
   :alt: Coverage Status



The CompStat gRPC API
---------------------------------

Because we are using ``AVRO`` instead of ``protobufs``, we cannot take advantage of the automatic API generation that ``gRPC`` offers. To help defray some of the cost of manually creating the API code, we have included some boilerplate code that initializes an ``INIT`` method, as well as a ``MONITOR`` method.

The API classes live in ``grpc_modules/compstat_grpc.py`` Each endpoint needs a ``Stub``, a ``Servicer``, a function that adds the endpoint to the ``gRPC`` server, as well as a main class that instantiates the ``gRPC`` stream. A discussion of how these are instantiated in the server can be found in :doc:`SciXtest.repositories` in the section describing the test :ref:`gRPC Server <APItests>`.

.. code-block:: python

   class CompStatInitStub(object):
      """The Stub for connecting to the CompStat init service."""
      def __init__(self, channel, avroserialhelper):
         """Constructor.
         Args
         channel A grpc.Channel.
         """
         self.initCompStat = channel.unary_stream(
            "/compstataapi.CompStatInit/initCompStat",
            request_serializer=avroserialhelper.avro_serializer,
            response_deserializer=avroserialhelper.avro_deserializer,
         )

.. code-block:: python

   class CompStatInitServicer(object):
      """The servicer definition for initiating jobs with the CompStat pipeline."""
      def initCompStat(self, request, context):
         context.set_code(grpc.StatusCode.UNIMPLEMENTED)
         context.set_details("Method not implemented!")
         raise NotImplementedError("Method not implemented!")

.. code-block:: python

   def add_CompStatInitServicer_to_server(servicer, server, avroserialhelper):
      """The actual methods for sending and receiving RPC calls."""
      rpc_method_handlers = {
         "initCompStat": grpc.unary_stream_rpc_method_handler(
               servicer.initCompStat,
               request_deserializer=avroserialhelper.avro_deserializer,
               response_serializer=avroserialhelper.avro_serializer,
         ),
      }
      generic_handler = grpc.method_handlers_generic_handler(
         "compstataapi.CompStatInit", rpc_method_handlers
      )
      server.add_generic_rpc_handlers((generic_handler,))

.. code-block:: python

   class CompStatInit(object):
      """The definition of the CompStat gRPC API and stream connections."""
      @staticmethod
      def initCompStat(
         request,
         target,
         options=(),
         channel_credentials=None,
         call_credentials=None,
         insecure=False,
         compression=None,
         wait_for_ready=None,
         timeout=None,
         metadata=None,
      ):
         return grpc.experimental.unary_stream(
               request,
               target,
               "/compstataapi.CompStatInit/initCompStat",
               options,
               channel_credentials,
               insecure,
               call_credentials,
               compression,
               wait_for_ready,
               timeout,
               metadata,
         )
