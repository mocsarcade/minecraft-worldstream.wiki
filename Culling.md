# Culling
WorldStream will cull, or filter out, certain blocks from output.

## Unsupported blocks
The following blocks are not supported by WorldStream and will never be sent out:
* Air (0)
* Nether Portal (90)
* End Portal (119, 209)
* Command Blocks (137, 176, 177)
* Banners (210, 211)

## Culling "interior" blocks
Blocks that are covered on all six faces by solid blocks will be culled out unless `cull-covered-blocks` is set to `false` in the configuration file. A "solid" block is defined as any block that occupies the entire 1x1x1 block space and does not have a transparent texture.