Osmosis 是一个强大的工具，用于处理和转换 OpenStreetMap (OSM) 数据。它可以执行各种操作，包括数据提取、合并、转换和过滤，适用于 OSM 数据的预处理和分析。以下是 Osmosis 的使用介绍，包括基本安装、常见命令和用例示例：

### 1. **安装 Osmosis**

Osmosis 是用 Java 编写的，因此需要 Java 环境。你可以从 Osmosis 的 GitHub 发布页面下载预编译的二进制文件。

1. **下载 Osmosis**:
   - 从 [Osmosis GitHub Releases](https://github.com/openstreetmap/osmosis/releases) 页面下载最新的 Osmosis 发行版（通常是 `.zip` 或 `.tar.gz` 文件）。

2. **解压缩**:
   - 解压下载的文件到你选择的目录。
   ```bash
   unzip osmosis-*.zip
   ```

3. **配置 Java**:
   - 确保你的系统上已经安装了 Java 运行环境（JRE）或 Java 开发工具包（JDK）。可以通过运行 `java -version` 检查是否已安装。

### 2. **基本命令**

Osmosis 的基本用法是通过命令行工具执行操作。以下是一些常见的命令和用例：

#### **提取数据**

从一个大区域的 OSM 文件中提取特定区域的数据。

```bash
osmosis --read-xml file="input.osm" --bounding-box top=40.73 left=-73.93 bottom=40.75 right=-73.91 --write-xml file="output.osm"
```

#### **合并数据**

将多个 OSM 文件合并为一个。

```bash
osmosis --read-xml file="input1.osm" --read-xml file="input2.osm" --merge --write-xml file="merged.osm"
```

#### **过滤数据**

提取特定类型的地理数据（如道路）。

```bash
osmosis --read-xml file="input.osm" --tag-filter accept-ways highway=* --write-xml file="roads.osm"
```

#### **转换数据格式**

将 OSM 数据转换为 PBF 格式，这是一种更紧凑的格式。

```bash
osmosis --read-xml file="input.osm" --write-pbf file="output.pbf"
```

### 3. **常见用例示例**

#### **提取特定城市的 OSM 数据**

假设你需要提取纽约市的 OSM 数据，你可以使用 `--bounding-box` 参数指定纽约市的地理范围：

```bash
osmosis --read-xml file="input.osm" --bounding-box top=45.0 left=-74.0 bottom=40.0 right=-73.0 --write-xml file="new-york.osm"
```

#### **从 PBF 文件中提取数据**

如果你的输入数据是 PBF 格式，你可以从中提取特定区域的数据：

```bash
osmosis --read-pbf file="input.pbf" --bounding-box top=40.73 left=-73.93 bottom=40.75 right=-73.91 --write-pbf file="output.pbf"
```

#### **合并多个 PBF 文件**

将多个 PBF 文件合并成一个：

```bash
osmosis --read-pbf file="input1.pbf" --read-pbf file="input2.pbf" --merge --write-pbf file="merged.pbf"
```

### 4. **详细命令选项**

Osmosis 提供了许多命令选项和参数，适合不同的需求：

- **`--read-xml`** 和 **`--read-pbf`**: 读取 OSM 数据（XML 或 PBF 格式）。
- **`--write-xml`** 和 **`--write-pbf`**: 写入 OSM 数据（XML 或 PBF 格式）。
- **`--bounding-box`**: 指定提取数据的地理范围。
- **`--tag-filter`**: 过滤特定的 OSM 标签（如道路、建筑等）。
- **`--merge`**: 合并多个输入文件。

### 5. **帮助和文档**

要获取 Osmosis 的完整命令和选项列表，可以使用帮助命令：

```bash
osmosis --help
```

这将显示 Osmosis 支持的所有命令和选项。你还可以查阅 [Osmosis Wiki](https://wiki.openstreetmap.org/wiki/Osmosis) 和 [Osmosis Documentation](https://wiki.openstreetmap.org/wiki/Osmosis/Quick_Usage) 获取更多详细信息和示例。

通过这些步骤和示例，你可以有效地使用 Osmosis 来处理和转换 OSM 数据，以满足你的特定需求。