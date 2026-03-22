FROM openpolicyagent/opa:latest

COPY opa_policies /policies

CMD ["run", "--server", "--addr=0.0.0.0:10000", "/policies"]