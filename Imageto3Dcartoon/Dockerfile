# ComfyUI for Ai photobooth

# Use a minimal Python base image (adjust version as needed)
FROM python:3.12-slim-bookworm

# Allow passing in your host UID/GID (defaults 1000:1000)
ARG UID=1000
ARG GID=1000

# Install OS deps, build tools for insightface/facexlib, and create the non-root user
RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      git \
      build-essential \
      cmake \
      libopencv-dev \
      python3-dev \
      libglib2.0-0 \
      libsm6 \
      libxext6 \
      libxrender-dev \
      libgomp1 \
      libgl1 \
      libglx-mesa0 \
      fonts-dejavu-core \
      fontconfig \
 && groupadd --gid ${GID} appuser \
 && useradd --uid ${UID} --gid ${GID} --create-home --shell /bin/bash appuser \
 && rm -rf /var/lib/apt/lists/*

# Install Mesa/GL and GLib so OpenCV can load libGL.so.1 for ComfyUI-VideoHelperSuite
RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      libgl1 \
      libglx-mesa0 \
      libglib2.0-0 \
      fonts-dejavu-core \
      fontconfig \
 && rm -rf /var/lib/apt/lists/*

# Copy and enable the startup script
COPY entrypoint.sh /entrypoint.sh
RUN chmod +x /entrypoint.sh

# Switch to non-root user
USER $UID:$GID

# make ~/.local/bin available on the PATH so scripts like tqdm, torchrun, etc. are found
ENV PATH=/home/appuser/.local/bin:$PATH

# Set the working directory
WORKDIR /app

# Clone and rename to "ComfyUI" in one command
RUN git clone --depth 1 https://github.com/Stiryourmind/ComfyUI-v0.3.59-for-AI-booth.git ComfyUI

# Change directory to the ComfyUI folder
WORKDIR /app/ComfyUI

# Upgrade pip, setuptools, and wheel first
RUN pip install --upgrade pip setuptools wheel

# Install ComfyUI dependencies
RUN pip install --no-cache-dir -r requirements.txt

# ==================== OPENCV VERSION CONTROL (STAGE 1) ====================
# Create constraints file with all 4 OpenCV modules at latest stable version
RUN echo "opencv-python==4.10.0.84" > /tmp/opencv-constraints.txt && \
    echo "opencv-python-headless==4.10.0.84" >> /tmp/opencv-constraints.txt && \
    echo "opencv-contrib-python==4.10.0.84" >> /tmp/opencv-constraints.txt && \
    echo "opencv-contrib-python-headless==4.10.0.84" >> /tmp/opencv-constraints.txt

# Apply constraint globally to prevent custom nodes from changing versions
# Set both PIP_CONSTRAINT (current) and PIP_BUILD_CONSTRAINT (future pip 26.2+)
ENV PIP_CONSTRAINT=/tmp/opencv-constraints.txt
ENV PIP_BUILD_CONSTRAINT=/tmp/opencv-constraints.txt

# Uninstall any existing OpenCV packages
RUN pip uninstall -y opencv-python opencv-python-headless \
    opencv-contrib-python opencv-contrib-python-headless || true

# Install all 4 OpenCV modules at latest stable version
RUN pip install --no-cache-dir \
    opencv-python==4.10.0.84 \
    opencv-python-headless==4.10.0.84 \
    opencv-contrib-python==4.10.0.84 \
    opencv-contrib-python-headless==4.10.0.84

# Verify installation
RUN python -c "import cv2; print('OpenCV Version:', cv2.__version__)"
# ==================== END STAGE 1 ====================

# ==================== FACENET-PYTORCH INSTALLATION ====================
# Install facenet-pytorch (latest stable version)
RUN pip install --no-cache-dir facenet-pytorch

# Verify facenet-pytorch installation
RUN python -c "from facenet_pytorch import MTCNN, InceptionResnetV1; print('facenet-pytorch installed successfully')"
# ==================== END FACENET-PYTORCH ====================

# ==================== CUSTOM NODES INSTALLATION ====================
# Copy custom nodes list
COPY --chown=$UID:$GID custom_nodes.txt /tmp/custom_nodes.txt

# Install custom nodes from list
WORKDIR /app/ComfyUI/custom_nodes
RUN while IFS= read -r repo || [ -n "$repo" ]; do \
      # Skip empty lines and comments
      if [ -n "$repo" ] && [ "${repo#\#}" = "$repo" ]; then \
        echo "Cloning $repo..."; \
        git clone --depth 1 "$repo" || echo "Failed to clone $repo"; \
      fi; \
    done < /tmp/custom_nodes.txt

# Install dependencies for all custom nodes
RUN for dir in */; do \
      if [ -f "$dir/requirements.txt" ]; then \
        echo "Installing dependencies for $dir..."; \
        pip install --no-cache-dir -r "$dir/requirements.txt" || echo "Failed to install dependencies for $dir"; \
      fi; \
    done
# ==================== END CUSTOM NODES ====================

# ==================== OPENCV VERSION CONTROL (STAGE 2) ====================
# Force reinstall all 4 OpenCV modules to ensure versions are locked
WORKDIR /app/ComfyUI
RUN pip uninstall -y opencv-python opencv-python-headless \
    opencv-contrib-python opencv-contrib-python-headless || true && \
    pip install --no-cache-dir --force-reinstall --no-deps \
    opencv-python==4.10.0.84 \
    opencv-python-headless==4.10.0.84 \
    opencv-contrib-python==4.10.0.84 \
    opencv-contrib-python-headless==4.10.0.84

# Final verification
RUN echo "========================================" && \
    echo "Final OpenCV Installation:" && \
    echo "========================================" && \
    pip list | grep opencv && \
    python -c "import cv2; print('OpenCV Version:', cv2.__version__)"
# ==================== END STAGE 2 ====================

# Return to ComfyUI directory
WORKDIR /app/ComfyUI

# (Optional) Clean up pip cache to reduce image size
RUN pip cache purge

# Expose the port that ComfyUI will use (change if needed)
EXPOSE 8188

# Run entrypoint first, then start ComfyUI
ENTRYPOINT ["/entrypoint.sh"]
CMD ["python","/app/ComfyUI/main.py","--listen","0.0.0.0"]
