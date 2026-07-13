ARG BASE_IMAGE
FROM ${BASE_IMAGE}

# The upstream image already contains Tesseract, English, and OSD data.
# Add Japanese language data for the configured jpn+eng OCR pipeline.
USER 0
RUN dnf install -y --best --nodocs --setopt=install_weak_deps=False dnf-plugins-core \
    && dnf config-manager --enable crb \
    && dnf install -y --best --nodocs --setopt=install_weak_deps=False \
      tesseract-langpack-jpn \
    && dnf clean all \
    && rm -rf /var/cache/dnf \
    && tesseract --list-langs

# Match the non-root user used by the upstream Docling image.
USER 1001
