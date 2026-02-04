FROM mambaorg/micromamba:1.5.10

COPY containers/environment.yml /tmp/environment.yml

RUN micromamba install -y -n base -f /tmp/environment.yml \
    && micromamba clean -a -y

USER root

ENV MAMBA_ROOT_PREFIX=/opt/conda
ENV PATH=/opt/conda/envs/base/bin:/opt/conda/bin:$PATH

RUN echo 'eval "$(micromamba shell hook --shell bash)"' > /etc/profile.d/micromamba.sh \
 && echo 'micromamba activate base' >> /etc/profile.d/micromamba.sh \
 && chmod +x /etc/profile.d/micromamba.sh

USER mambauser
WORKDIR /workspace

ENTRYPOINT ["/usr/local/bin/_entrypoint.sh"]
CMD ["bash"]
