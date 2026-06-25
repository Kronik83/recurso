---
name: Game Assets Pipeline
description: Pipeline de assets para juegos: importación, optimización, compresión, formatos, LODs, texturas, shaders, animaciones, audio y automatización CI/CD del procesado de contenido.
---

# Game Assets Pipeline

## Descripción general

El pipeline de assets es el sistema que transforma contenido crudo de artistas (modelos, texturas, animaciones, audio) en datos optimizados para el motor de juego. Este skill cubre formatos, herramientas, optimizaciones y automatización del pipeline de contenido.

## Arquitectura del pipeline

```
Artistas → Archivos fuente → Importador → Procesador → Compresor → Empaquetador → Motor
  │             │               │             │            │            │           │
FBX/GLTF     PNG/EXR       meshoptimizer  Normalmap    BCn/ASTC     Bundle       Runtime
Maya/Blender TGA/TIFF      FBX SDK        Generator    OggVorbis    PAK/Asset    Loading
                               │             │            │
                          Skeleton      Atlas       Mipmap
                          Extracción    Generator    Generation
```

## Formatos de assets

### Modelos y mallas

| Formato | Uso | Pros | Contras |
|---------|-----|------|---------|
| FBX | Intercambio universal | Soporte en todos los DCCs | Binario, propietario |
| GLTF 2.0 | Web y runtime | Abierto, JSON/binary | Menos features que FBX |
| OBJ | Modelos simples | Sencillo, texto | Sin animación, sin materiales PBR |
| PLY | Escaneo 3D | Punto de nube, high-poly | Sin animación |
| USD/USDZ | Pipeline Pixar/Apple | Escalable, layering | Complejo, pesado |

### Texturas

| Formato | Canales | Compresión | Uso |
|---------|---------|------------|-----|
| PNG | RGBA | Lossless | Albedo, máscaras, UI |
| TGA | RGBA | Sin compresión | Legacy, buffers intermedios |
| EXR | HDR (float) | Lossless/ZIP | HDRI, environment maps |
| TIFF | RGBA + capas | LZW/ZIP | Fotogrametría, escaneo |
| KTX2 | BCn/ASTC/ETC2 | GPU nativa | Runtime, streaming |

### Audio

| Formato | Compresión | Uso |
|---------|------------|-----|
| WAV | Sin compresión | SFX cortos, raw |
| Ogg Vorbis | Lossy (~10:1) | Música, SFX largos |
| MP3 | Lossy (~11:1) | Música (legacy) |
| Opus | Lossy (~12:1) | Voz, streaming (latencia baja) |
| FLAC | Lossless (~2:1) | Archivo, música de alta calidad |

## Pipeline de modelos

### Importación

```cpp
class ModelImporter {
public:
    Model importFBX(const std::string& path, const ImportSettings& settings) {
        Assimp::Importer importer;
        const aiScene* scene = importer.ReadFile(path,
            aiProcess_Triangulate |
            aiProcess_GenNormals |
            aiProcess_CalcTangentSpace |
            aiProcess_OptimizeMeshes |
            aiProcess_JoinIdenticalVertices |
            aiProcess_GlobalScale);

        if (!scene) throw std::runtime_error(importer.GetErrorString());

        Model model;
        for (unsigned i = 0; i < scene->mNumMeshes; i++) {
            Mesh mesh = processMesh(scene->mMeshes[i], settings);
            model.meshes.push_back(mesh);
        }

        if (scene->HasAnimations()) {
            for (unsigned i = 0; i < scene->mNumAnimations; i++) {
                Animation anim = processAnimation(scene->mAnimations[i]);
                model.animations.push_back(anim);
            }
        }

        if (scene->HasMaterials()) {
            for (unsigned i = 0; i < scene->mNumMaterials; i++) {
                Material mat = processMaterial(scene->mMaterials[i], settings.textureDir);
                model.materials.push_back(mat);
            }
        }

        return model;
    }

private:
    Mesh processMesh(const aiMesh* mesh, const ImportSettings& settings) {
        Mesh result;
        result.vertices.reserve(mesh->mNumVertices);

        for (unsigned i = 0; i < mesh->mNumVertices; i++) {
            Vertex v;
            v.position = {mesh->mVertices[i].x, mesh->mVertices[i].y, mesh->mVertices[i].z};

            if (mesh->HasNormals())
                v.normal = {mesh->mNormals[i].x, mesh->mNormals[i].y, mesh->mNormals[i].z};

            if (mesh->HasTangentsAndBitangents())
                v.tangent = {mesh->mTangents[i].x, mesh->mTangents[i].y, mesh->mTangents[i].z};

            if (mesh->HasTextureCoords(0))
                v.uv = {mesh->mTextureCoords[0][i].x, mesh->mTextureCoords[0][i].y};

            if (mesh->HasVertexColors(0))
                v.color = {
                    mesh->mColors[0][i].r,
                    mesh->mColors[0][i].g,
                    mesh->mColors[0][i].b,
                    mesh->mColors[0][i].a
                };

            result.vertices.push_back(v);
        }

        for (unsigned i = 0; i < mesh->mNumFaces; i++) {
            auto& face = mesh->mFaces[i];
            for (unsigned j = 0; j < face.mNumIndices; j++)
                result.indices.push_back(face.mIndices[j]);
        }

        result.materialIndex = mesh->mMaterialIndex;

        // Optimizar
        optimizeMesh(result, settings);

        return result;
    }

    void optimizeMesh(Mesh& mesh, const ImportSettings& settings) {
        // Cache optimization
        meshopt_optimizeVertexCache(mesh.indices.data(), mesh.indices.size(),
                                     mesh.vertices.size());

        // Overdraw optimization
        meshopt_optimizeOverdraw(mesh.indices.data(), mesh.indices.size(),
                                 &mesh.vertices[0].position.x, mesh.vertices.size(),
                                 sizeof(Vertex), 1.0f);

        // Vertex fetch optimization
        meshopt_optimizeVertexFetch(mesh.vertices.data(), mesh.indices.data(),
                                    mesh.indices.size(), mesh.vertices.size(),
                                    sizeof(Vertex));
    }
};
```

### Generación de LODs

```cpp
class LODGenerator {
public:
    void generateLODs(Mesh& mesh, int levels = 3) {
        mesh.lods.clear();
        mesh.lods.push_back({1.0f, mesh}); // LOD0: full detail

        float reductions[] = {0.5f, 0.75f, 0.9f};
        float distances[] = {20.0f, 50.0f, 100.0f};

        for (int i = 0; i < levels; i++) {
            Mesh lodMesh = simplifyMesh(mesh, reductions[i]);
            lodMesh.lodDistance = distances[i];
            lodMesh.lodScreenRatio = 1.0f - (i + 1) * 0.25f;
            mesh.lods.push_back({reductions[i], lodMesh});
        }
    }

    Mesh simplifyMesh(const Mesh& mesh, float reduction) {
        Mesh result;
        result.vertices = mesh.vertices;
        result.indices.resize(mesh.indices.size() * (1 - reduction));

        size_t targetCount = mesh.indices.size() * (1 - reduction);
        size_t actualCount = meshopt_simplifySloppy(
            result.indices.data(), mesh.indices.data(), mesh.indices.size(),
            &mesh.vertices[0].position.x, mesh.vertices.size(), sizeof(Vertex),
            targetCount, 0.01f);

        result.indices.resize(actualCount);
        result.materialIndex = mesh.materialIndex;

        return result;
    }
};

// Mesh collider simplificado para físicas
class CollisionMeshGenerator {
public:
    Mesh generateCollisionMesh(const Mesh& highPoly) {
        Mesh collider;
        collider.vertices = highPoly.vertices;
        collider.indices = highPoly.indices;

        // Simplificar drásticamente para colisiones
        size_t targetIndices = std::min(highPoly.indices.size() / 10, size_t(256));
        size_t newCount = meshopt_simplifySloppy(
            collider.indices.data(), highPoly.indices.data(), highPoly.indices.size(),
            &highPoly.vertices[0].position.x, highPoly.vertices.size(), sizeof(Vertex),
            targetIndices, 0.1f);

        collider.indices.resize(newCount);
        return collider;
    }
};
```

## Pipeline de texturas

### Compresión

```cpp
class TextureCompressor {
public:
    void processTexture(const std::string& inputPath, const TextureSettings& settings) {
        Image img(inputPath);

        // Generar mipmaps
        std::vector<Image> mipChain = generateMipChain(img, settings.maxMips);

        for (auto& mip : mipChain) {
            CompressedMip compressed;

            switch (settings.format) {
                case TextureFormat::BC1: // DXT1, RGB, no alpha
                    compressed.data = compressBC1(mip);
                    break;
                case TextureFormat::BC3: // DXT5, RGBA
                    compressed.data = compressBC3(mip);
                    break;
                case TextureFormat::BC5: // RGTC, normals
                    compressed.data = compressBC5(mip);
                    break;
                case TextureFormat::BC7: // High quality RGBA
                    compressed.data = compressBC7(mip, settings.quality);
                    break;
                case TextureFormat::ASTC_4x4:
                    compressed.data = compressASTC(mip, 4, 4, settings.quality);
                    break;
                case TextureFormat::ETC2_RGBA:
                    compressed.data = compressETC2(mip);
                    break;
            }

            compressed.width = mip.width;
            compressed.height = mip.height;
            compressed.size = compressed.data.size();
            m_compressedMips.push_back(compressed);
        }

        // Empaquetar como KTX2
        writeKTX2(settings.outputPath, m_compressedMips, settings.format);
    }

private:
    std::vector<Image> generateMipChain(const Image& img, int maxLevels) {
        std::vector<Image> chain;
        chain.push_back(img);

        Image current = img;
        int level = 1;
        while (current.width > 1 || current.height > 1) {
            if (level >= maxLevels) break;

            Image next;
            next.width = std::max(1, current.width / 2);
            next.height = std::max(1, current.height / 2);
            next.channels = current.channels;
            next.data.resize(next.width * next.height * next.channels);

            // Box filter downscale
            for (int y = 0; y < next.height; y++) {
                for (int x = 0; x < next.width; x++) {
                    for (int c = 0; c < next.channels; c++) {
                        float sum = 0;
                        for (int dy = 0; dy < 2; dy++)
                            for (int dx = 0; dx < 2; dx++)
                                sum += current.getPixel(x*2+dx, y*2+dy, c);
                        next.setPixel(x, y, c, sum / 4.0f);
                    }
                }
            }

            chain.push_back(next);
            current = next;
            level++;
        }

        return chain;
    }
};
```

## Pipeline de animaciones

### Compresión de animaciones

```cpp
struct AnimationClip {
    std::string name;
    float duration;
    float fps;
    std::vector<BoneTrack> tracks;  // por hueso
};

struct BoneTrack {
    int boneIndex;
    std::vector<Keyframe<Vec3>> positions;
    std::vector<Keyframe<Quat>> rotations;
    std::vector<Keyframe<Vec3>> scales;
};

class AnimationCompressor {
public:
    void compress(AnimationClip& clip, float tolerance = 0.01f) {
        for (auto& track : clip.tracks) {
            compressTrack(track.positions, tolerance);
            compressTrack(track.rotations, tolerance * 0.1f); // quats son más sensibles
            compressTrack(track.scales, tolerance);
        }
    }

private:
    template<typename T>
    void compressTrack(std::vector<Keyframe<T>>& keyframes, float tolerance) {
        if (keyframes.size() < 3) return;

        // Keyframe reduction: remove frames that can be interpolated
        std::vector<Keyframe<T>> reduced;
        reduced.push_back(keyframes.front());

        for (size_t i = 1; i < keyframes.size() - 1; i++) {
            // Interpolate between prev and next
            float t = (keyframes[i].time - keyframes[i-1].time) /
                      (keyframes[i+1].time - keyframes[i-1].time);
            T interpolated = lerp(keyframes[i-1].value, keyframes[i+1].value, t);

            // If the interpolated value is close enough, skip this keyframe
            float error = distance(interpolated, keyframes[i].value);
            if (error > tolerance) {
                reduced.push_back(keyframes[i]);
            }
        }

        reduced.push_back(keyframes.back());
        keyframes = reduced;
    }

    // Quantización: reducir precisión de floats
    template<typename T>
    void quantize(std::vector<Keyframe<T>>& keyframes, int bits = 16) {
        for (auto& kf : keyframes) {
            kf.value = quantizeValue(kf.value, bits);
        }
    }
};
```

### Retargeting de animaciones

```cpp
class AnimationRetargeter {
public:
    AnimationClip retarget(const AnimationClip& source,
                           const Skeleton& sourceSkel,
                           const Skeleton& targetSkel) {
        AnimationClip result;
        result.name = source.name;
        result.duration = source.duration;
        result.fps = source.fps;

        // Build bone mapping
        std::unordered_map<int, int> boneMap;
        for (int i = 0; i < sourceSkel.bones.size(); i++) {
            auto& srcBone = sourceSkel.bones[i];
            auto it = targetSkel.boneMap.find(srcBone.name);
            if (it != targetSkel.boneMap.end()) {
                boneMap[i] = it->second;
            }
        }

        for (auto& srcTrack : source.tracks) {
            if (boneMap.count(srcTrack.boneIndex)) {
                BoneTrack dstTrack;
                dstTrack.boneIndex = boneMap[srcTrack.boneIndex];
                auto& srcBone = sourceSkel.bones[srcTrack.boneIndex];
                auto& dstBone = targetSkel.bones[dstTrack.boneIndex];

                for (auto& pos : srcTrack.positions) {
                    // Apply rest pose offset
                    Vec3 localPos = srcBone.restPosition * pos.value;
                    dstTrack.positions.push_back({
                        pos.time,
                        dstBone.restPosition.inverse() * localPos
                    });
                }

                for (auto& rot : srcTrack.rotations) {
                    Quat localRot = srcBone.restRotation * rot.value;
                    dstTrack.rotations.push_back({
                        rot.time,
                        dstBone.restRotation.inverse() * localRot
                    });
                }

                result.tracks.push_back(dstTrack);
            }
        }

        return result;
    }
};
```

## Empaquetado de assets

### Sistema de bundles

```cpp
class AssetBundleBuilder {
public:
    void buildBundle(const std::string& outputPath,
                     const std::vector<AssetRef>& assets) {
        BundleHeader header;
        header.magic = 0x41535345; // "ESSA"
        header.version = 2;
        header.assetCount = assets.size();

        std::vector<uint8_t> blob;
        std::vector<AssetEntry> entries;

        uint64_t offset = sizeof(BundleHeader) +
                          assets.size() * sizeof(AssetEntry);

        for (auto& asset : assets) {
            std::vector<uint8_t> data = serializeAsset(asset);

            AssetEntry entry;
            entry.id = asset.id;
            entry.type = asset.type;
            entry.offset = offset;
            entry.size = data.size();
            entry.decompressedSize = data.size();
            entry.compression = Compression::LZ4;

            // Compress
            std::vector<uint8_t> compressed = compressLZ4(data);
            if (compressed.size() < data.size()) {
                entry.size = compressed.size();
                entry.compression = Compression::LZ4;
                blob.insert(blob.end(), compressed.begin(), compressed.end());
            } else {
                blob.insert(blob.end(), data.begin(), data.end());
            }

            offset += entry.size;
            header.totalSize += data.size();
            entries.push_back(entry);
        }

        // Write bundle file
        std::ofstream out(outputPath, std::ios::binary);
        out.write(reinterpret_cast<char*>(&header), sizeof(header));
        out.write(reinterpret_cast<char*>(entries.data()),
                  entries.size() * sizeof(AssetEntry));
        out.write(reinterpret_cast<char*>(blob.data()), blob.size());
    }

private:
    struct BundleHeader {
        uint32_t magic;
        uint32_t version;
        uint32_t assetCount;
        uint64_t totalSize;
        uint32_t crc32;
    };

    struct AssetEntry {
        uint64_t id;
        AssetType type;
        uint64_t offset;
        uint64_t size;
        uint64_t decompressedSize;
        Compression compression;
        uint32_t crc32;
    };
};
```

## Automatización CI/CD

### Pipeline de assets en GitHub Actions

```yaml
# .github/workflows/asset-pipeline.yml
name: Asset Pipeline
on:
  push:
    paths:
      - 'art_source/**'
      - 'assets/**'

jobs:
  process-assets:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          lfs: true

      - name: Import and optimize models
        run: |
          AssetImporter --input art_source/models/ --output build/assets/models/ \
            --optimize --generate-lods 3 --generate-collision

      - name: Compress textures
        run: |
          TextureProcessor --input art_source/textures/ --output build/assets/textures/ \
            --format BC7 --quality high --generate-mips

      - name: Compress animations
        run: |
          AnimationProcessor --input art_source/animations/ --output build/assets/animations/ \
            --compress --tolerance 0.01 --retarget skeleton.fbx

      - name: Build asset bundles
        run: |
          AssetBundler --input build/assets/ --output build/bundles/ \
            --platform pc --compression lz4 --chunk-size 64MB

      - name: Validate assets
        run: |
          AssetValidator --input build/bundles/ \
            --check-textures --check-lods --check-animations --check-audio

      - name: Upload artifacts
        uses: actions/upload-artifact@v4
        with:
          name: game-assets-${{ github.sha }}
          path: build/bundles/
```

## Convenciones y estándares

### Nombrado de assets

```
Categoría:    prefijo_objeto_variante_descripción
Ejemplo:      t_concrete_wall_01_albedo.dds

Prefijos:
  t_      → texture
  m_      → mesh
  a_      → animation
  mat_    → material
  sk_     → skeleton
  fx_     → effect/shader
  s_      → sound
  prefab_ → prefab
```

### Unidades y escala

- **Distancia**: 1 unidad = 1 metro
- **Eje Y**: Up
- **Rotación**: Quaternions, Euler degrees
- **Escala**: 1:1 con el mundo real
- **Pivotes**: En la base del objeto (personajes: planta del pie)
- **Orientación**: +Z forward, +X right, +Y up

### Budgets por plataforma

| Métrica | PC High | PC Medium | Console | Mobile |
|---------|---------|-----------|---------|--------|
| Polígonos/escena | 5M | 2M | 1.5M | 200K |
| Personaje principal | 50K tris | 30K tris | 25K tris | 10K tris |
| NPC | 15K tris | 10K tris | 8K tris | 3K tris |
| Textura personaje | 4096² | 2048² | 2048² | 1024² |
| Textura ambiente | 2048² | 1024² | 1024² | 512² |
| Animaciones por personaje | 5 | 3 | 3 | 2 |
| Fuentes de audio simultáneas | 64 | 48 | 32 | 16 |
