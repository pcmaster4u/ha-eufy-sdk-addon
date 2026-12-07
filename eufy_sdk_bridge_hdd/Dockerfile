# Local Home Assistant app: the published eufy-sdk bridge app 0.9.0 with the HomeBase 3 drive fix
# and earlier days' recording lists (GET /recordings/<sn>?day=YYYY-MM-DD).
#
# Base: ghcr.io/mega-yfue/addon-eufy-sdk-bridge:0.9.0, pinned by its multi-arch index digest (amd64 + arm64).
# It carries bridge 0.8.0 (/app/src) and eufy-sdk 0.6.0 (/app/node_modules/@mega-yfue/eufy-sdk/dist).
# Replaced:
#   SDK    dist/index.js(.map)        built from pcmaster4u/eufy-sdk@f8ee827c (v0.6.0 + the fix)
#   bridge src/recordings.mjs,
#          src/recording-archive.mjs,
#          src/http-routes.mjs        from pcmaster4u/ha-eufy-sdk-bridge@2a2ca47 (0.8.0 + the fix)
# Added:
#   bridge src/recording-history.mjs  from the same commit
# The build stops if the base files are not the ones the fix was made against.
FROM ghcr.io/mega-yfue/addon-eufy-sdk-bridge:0.9.0@sha256:fab9c848476cf19a5c5c2f0207b2b430533d0fc9abe0b86ee3d8265705a517f2

ARG SDK_DIR=/app/node_modules/@mega-yfue/eufy-sdk

RUN printf '%s  %s\n' \
      fbaf0a917c630b9c4aa672c718a63eb1b8d109d0d0a1be3c2bc2efe16951655d "${SDK_DIR}/dist/index.js" \
      7a9fba7e6160833c8ca61311880ff4defe86ee78a708fcd891455c9cc35c2713 /app/src/recordings.mjs \
      89718dffa18ab4ec23cb5e0e94fe65ba17c22a184743b53a8e84bbe9c7f1db09 /app/src/recording-archive.mjs \
      033911f8d2f806fc61162fd53412e4ed6b2dc6cc9a2eaab890421e72d4b2c211 /app/src/http-routes.mjs \
    | sha256sum -c - \
 && test ! -e /app/src/recording-history.mjs

COPY patch/sdk/index.js patch/sdk/index.js.map ${SDK_DIR}/dist/
COPY patch/bridge/recordings.mjs patch/bridge/recording-archive.mjs patch/bridge/recording-history.mjs \
     patch/bridge/http-routes.mjs /app/src/
COPY licenses/ /usr/share/licenses/eufy-hdd-fix/

RUN printf '%s  %s\n' \
      5500b2077141252d1065560731cf8991c89043e94018b6b675175a33464601cf "${SDK_DIR}/dist/index.js" \
      1d1aa43f8be5f38ef5a9c4480f7e9eff06a9f48feb29d9fcc670a11f0535387e /app/src/recordings.mjs \
      602c3ee84621e74371baf6f2f8fe9538571381d41ce555091e86c8e4d3ded584 /app/src/recording-archive.mjs \
      5fb07cdd07bd6b1a6ef7fc5bc4cb0a102e9aed5b172943cffa7c1b76628c16f4 /app/src/recording-history.mjs \
      d3feb0252783b18871dede2eaf075cbf27ad8bcbdeb531d86e54d05a536f79d5 /app/src/http-routes.mjs \
    | sha256sum -c - \
 && cd /app \
 && node --input-type=module -e "import('@mega-yfue/eufy-sdk').then(() => import('./src/recordings.mjs')).then(() => import('./src/recording-archive.mjs')).then(() => import('./src/http-routes.mjs')).then(() => console.log('patched modules load'))"

LABEL org.opencontainers.image.title="Home Assistant app: eufy-sdk bridge (HDD fix)" \
      org.opencontainers.image.source="https://github.com/pcmaster4u/ha-eufy-sdk-bridge/tree/fix/storage-path-from-row"

CMD [ "/run.sh" ]
