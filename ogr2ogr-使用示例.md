强大的地理数据格式转换和处理工具。

### `ogr2ogr` 参数介绍

#### 主要选项说明

- `-of <output_format>` : 设定输出文件格式。例如 `GeoJSON`, `GPKG`, `ESRI Shapefile` 等。
- `-append` : 将数据追加到现有输出文件中。
- `-update` : 以更新模式打开输出文件。
- `-overwrite` : 如果输出文件已存在，则覆盖。
- `-sql <SQL_query>` : 使用 SQL 查询从输入数据中筛选数据。
- `-where <SQL_where_clause>` : 使用 SQL WHERE 子句筛选数据。
- `-select <field_list>` : 选择要导出的字段。
- `-fieldTypeToString <field_list>` : 将字段类型转换为字符串类型。
- `-simplify <tolerance>` : 对几何形状进行简化。
- `-spat <xmin> <ymin> <xmax> <ymax>` : 裁剪数据到指定的空间范围。
- `--config <key> <value>` : 设置 GDAL 配置选项。
- `--format <format>` : 设定格式。
- `--verbose` : 显示详细的处理信息。
- `--quiet` : 静默模式，不显示处理信息。


#### 1. **基本选项**

- `-f` or `-of` and `-if` : 指定输出文件的格式。
  ```sh
  ogr2ogr -of "GeoJSON" -if "ESRI Shapefile" output.geojson input.shp
  ```
  支持的格式包括 Shapefile (`ESRI Shapefile`), GeoJSON (`GeoJSON`), KML (`KML`), GeoPackage (`GPKG`), PostGIS (`PostgreSQL`), 等。

- `-overwrite` : 如果输出文件已存在，则覆盖。
  ```sh
  ogr2ogr -f "GeoJSON" -overwrite output.geojson input.shp
  ```

- `-append` : 将数据追加到现有的输出文件中。
  ```sh
  ogr2ogr -f "GeoJSON" -append output.geojson input.shp
  ```

- `-nln` : 指定输出图层的名称。
  ```sh
  ogr2ogr -f "GeoJSON" output.geojson input.shp -nln new_layer_name
  ```

#### 2. **数据筛选和处理**

- `-sql` : 使用 SQL 查询从输入数据中筛选记录。
  ```sh
  ogr2ogr -f "GeoJSON" output.geojson input.shp -sql "SELECT name, geometry FROM layer WHERE type = 'road'"
  ```
  这个选项允许你使用 SQL 查询从输入数据中选择特定的记录或字段。

- `-where` : 使用 SQL WHERE 子句筛选数据。
  ```sh
  ogr2ogr -f "GeoJSON" output.geojson input.shp -where "type = 'road'"
  ```
  与 `-sql` 类似，但更简洁，只支持基本的 SQL WHERE 子句。

- `-select` : 选择要导出的字段。
  ```sh
  ogr2ogr -f "GeoJSON" output.geojson input.shp -select field1,field2
  ```
  只导出指定的字段，忽略其他字段。

- `-fieldTypeToString` : 将字段类型转换为字符串类型。
  ```sh
  ogr2ogr -f "GeoJSON" output.geojson input.shp -fieldTypeToString All
  ```
  将所有字段的类型转换为字符串。也可以指定具体的字段。

- `-simplify` : 简化几何形状。
  ```sh
  ogr2ogr -f "GeoJSON" output.geojson input.shp -simplify 0.01
  ```
  对几何形状进行简化，以减少数据复杂性和文件大小。`0.01` 是简化的容差值。

#### 3. **数据裁剪和合并**

- `-clipsrc` : 裁剪数据到指定的边界框。
  ```sh
  ogr2ogr -f "GeoJSON" output.geojson input.shp -clipsrc xmin ymin xmax ymax
  ```
  裁剪数据到指定的边界框（以经纬度或其他坐标单位）。

- `-spat` : 裁剪数据到指定的空间范围。
  ```sh
  ogr2ogr -f "GeoJSON" output.geojson input.shp -spat xmin ymin xmax ymax
  ```
  `-spat` 用于根据空间范围裁剪数据，通常以地理坐标表示。

#### 4. **数据源创建和设置**

- `-dsco` : 指定数据源创建选项。
  ```sh
  ogr2ogr -f "ESRI Shapefile" output.shp input.shp -dsco SHPT=POINT
  ```
  适用于支持创建选项的数据源格式。例如，`SHPT` 选项用于 Shapefile 格式，指定几何类型（如 `POINT`、`POLYGON` 等）。

- `-a_srs` : 指定附加坐标参考系统。
  ```sh
  ogr2ogr -f "GeoJSON" output.geojson input.shp -a_srs EPSG:4326
  ```
  附加坐标参考系统到目标数据集中，适用于目标数据没有坐标参考系统时。

- `-nlt` : 指定输出图层的几何类型。
  ```sh
  ogr2ogr -f "GeoJSON" output.geojson input.shp -nlt POLYGON
  ```
  指定输出图层的几何类型，如 `POINT`、`LINESTRING`、`POLYGON`。

#### 5. **压缩和优化**

- `-lco` : 指定图层创建选项。
  ```sh
  ogr2ogr -f "GPKG" output.gpkg input.shp -lco SPATIALITE=YES
  ```
  用于创建数据源时的选项。例如，在 GeoPackage 中启用 Spatialite 支持。

- `-nlt` : 指定图层的几何类型。
  ```sh
  ogr2ogr -f "GeoJSON" output.geojson input.shp -nlt POINT
  ```
  指定输出图层的几何类型。

### 示例

#### 示例 1: 将 Shapefile 转换为 GeoJSON，并选择特定字段

```sh
ogr2ogr -f "GeoJSON" output.geojson input.shp -select field1,field2
```
只将 `field1` 和 `field2` 字段转换为 GeoJSON。

#### 示例 2: 使用 SQL 查询从 Shapefile 中筛选数据

```sh
ogr2ogr -f "GeoJSON" output.geojson input.shp -sql "SELECT name, geometry FROM layer WHERE type = 'road'"
```
选择 `name` 和 `geometry` 字段，并过滤出 `type` 为 `road` 的记录。

#### 示例 3: 将 Shapefile 转换为 GeoPackage，并设置坐标参考系统

```sh
ogr2ogr -f "GPKG" output.gpkg input.shp -t_srs EPSG:4326
```
将数据转换为 GeoPackage 格式，并将坐标参考系统设置为 WGS84（EPSG:4326）。

#### 示例 4: 将 `.pbf` 文件转换为 `.gpkg`

首先，将 `.pbf` 文件转换为 `.osm` 文件（如果直接转换不支持）：
```sh
osmconvert input.pbf -o=intermediate.osm
```

然后使用 `ogr2ogr` 进行转换：
```sh
ogr2ogr -f "GPKG" output.gpkg intermediate.osm
```

#### 示例 5: 裁剪数据到指定边界框

```sh
ogr2ogr -f "GeoJSON" output.geojson input.shp -clipsrc 10 10 20 20
```
裁剪数据到经纬度边界框 `[10, 10, 20, 20]`。

### 总结

`ogr2ogr` 是一个功能强大的工具，适用于各种地理数据转换、筛选和处理任务。通过合理配置不同的选项，你可以完成各种复杂的数据转换和处理操作。对于更多详细信息和选项，可以查阅 [GDAL ogr2ogr官方文档]( https://gdal.org/programs/ogr2ogr.html) 或使用 `ogr2ogr --help` 命令查看帮助信息。
