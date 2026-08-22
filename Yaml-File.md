### [[中文版 (Chinese)]](https://github.com/topling/rockside/wiki/Yaml-File)

# Overview

Yaml is generally considered to be a superset of json. Compared with json, yaml is more suitable for configuration files. Easy Migrate uses the same JSON/YAML format; see [Easy Migration to ToplingDB](https://github.com/topling/sideplugin-wiki-en/wiki/Easy-Migrate-Without-Code-Change).

# Yaml in ToplingDB

```c++
class SidePluginRepo {
 public:
  // ...
  Status ImportAutoFile(const Slice& fname); // Automatically call Json(.json,.js) or Yaml(.yaml,.yml) according to the suffix
  Status ImportJsonFile(const Slice& fname);
  Status ImportYamlFile(const Slice& fname);
  // ...
};
```

[YAML 入门教程](https://www.runoob.com/w3cnote/yaml-intro.html)

[阮一峰 的 Yaml 教程](http://www.ruanyifeng.com/blog/2016/07/yaml.html)