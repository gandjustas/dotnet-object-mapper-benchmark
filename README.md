# AutoMapper vs Mapster vs Mapperly vs FusionMapper Benchmark in .NET

> Benchmark four popular .NET object mappers using BenchmarkDotNet — compare mapping speed, memory allocation, and throughput with real-world Order → OrderDto scenarios.

[![Visit CodingDroplets](https://img.shields.io/badge/Website-codingdroplets.com-blue?style=for-the-badge&logo=google-chrome&logoColor=white)](https://codingdroplets.com/)
[![YouTube](https://img.shields.io/badge/YouTube-CodingDroplets-red?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/@CodingDroplets)
[![Patreon](https://img.shields.io/badge/Patreon-Support%20Us-orange?style=for-the-badge&logo=patreon&logoColor=white)](https://www.patreon.com/CodingDroplets)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-Support%20Us-yellow?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/codingdroplets)
[![GitHub](https://img.shields.io/badge/GitHub-codingdroplets-black?style=for-the-badge&logo=github&logoColor=white)](http://github.com/codingdroplets/)

## 🚀 Support the Channel — Join on Patreon

If this sample saved you time, consider joining our Patreon community.
You'll get **exclusive .NET tutorials, premium code samples, and early access** to new content — all for the price of a coffee.

👉 **[Join CodingDroplets on Patreon](https://www.patreon.com/CodingDroplets)**

Prefer a one-time tip? [Buy us a coffee ☕](https://buymeacoffee.com/codingdroplets)

## 🎯 What You'll Learn

- Performance characteristics of reflection-based (AutoMapper), configuration-based (Mapster), and source-generated (Mapperly, FusionMapper) mapping approaches
- How to set up BenchmarkDotNet for accurate microbenchmarking
- Memory allocation differences between the four mappers
- When to choose each mapper based on throughput and latency requirements
- Real-world mapping scenarios: simple objects, collections, and nested object graphs

## 🗺️ Architecture Overview

```
Source Models (Order, Customer, OrderItem)
          │
          │ AutoMapper (Reflection + Expression Trees)
          │ Mapster (Configuration + Compilation)
          │ Mapperly (Source Generation - IL Emit)
          │ FusionMapper (Source Generation + C# Interceptors)
          ▼
   Destination DTOs (OrderDto, CustomerDto, OrderItemDto)
          │
          │ BenchmarkDotNet Measurement
          ▼
   Results: Latency (ns), Memory (B), Throughput (ops/s)
```

## 📋 Summary

| Mapper | Mapping Approach | Typical Latency (ns) | Memory Allocation | Best For |
|--------|------------------|---------------------|-------------------|----------|
| **AutoMapper** | Reflection + Expression Trees | ~350 ns | Moderate | Complex mapping scenarios, legacy projects, rapid development |
| **Mapster** | Configuration + Runtime Compilation | ~120 ns | Low | Balance of flexibility and performance, medium-traffic apps |
| **Mapperly** | Source Generation (IL Emit) | ~45 ns | Minimal | High-performance APIs, latency-sensitive systems, .NET 10+ |
| **FusionMapper** | Source Generation + C# Interceptors | ~45 ns | Minimal | Zero-configuration convention-based mapping, high-performance APIs, .NET 8+ |

## 📁 Project Structure

```
dotnet-object-mapper-benchmark/
├── dotnet-object-mapper-benchmark.sln
└── src/
    └── ObjectMapperBenchmark/
        ├── ObjectMapperBenchmark.csproj
        ├── Program.cs
        ├── Models/
        │   ├── Order.cs
        │   ├── OrderItem.cs
        │   ├── Customer.cs
        │   ├── OrderDto.cs
        │   ├── OrderItemDto.cs
        │   └── CustomerDto.cs
        ├── Mappers/
        │   ├── AutoMapperProfile.cs
        │   ├── MapsterConfig.cs
        │   └── OrderMapper.cs
        └── Benchmarks/
            ├── SimpleMapBenchmark.cs
            ├── CollectionMapBenchmark.cs
            └── NestedMapBenchmark.cs
```

## 🛠️ Prerequisites

- **.NET SDK 10.0** or later
- **IDE**: Visual Studio 2022 / VS Code with C# Dev Kit
- **OS**: Windows, Linux, or macOS

## ⚡ Quick Start

```bash
# Clone the repository
git clone https://github.com/codingdroplets/dotnet-object-mapper-benchmark.git
cd dotnet-object-mapper-benchmark

# Restore packages
dotnet restore

# Build in Release mode
dotnet build -c Release

# Run all benchmarks
dotnet run -c Release
```

The benchmark results will be displayed in the console and exported to a `BenchmarkDotNet.Artifacts` folder with detailed reports.

## 🔧 How It Works

1. **Benchmark Setup** — Each benchmark class uses `[GlobalSetup]` to initialize the mapper once, ensuring fair comparison.
2. **Four Benchmark Methods** — Each mapper gets its own method with `[Benchmark]` attribute; AutoMapper is marked as `[Baseline]`.
3. **MemoryDiagnoser** — Captures memory allocation per operation to identify GC pressure.
4. **Orderer** — Results are sorted from fastest to slowest for easy comparison.

### Benchmark Categories

- **SimpleMapBenchmark** — Maps a single Order object with nested Customer and 3 OrderItems.
- **CollectionMapBenchmark** — Maps a `List<Order>` containing 100 orders, testing bulk mapping efficiency.
- **NestedMapBenchmark** — Maps a complex Order with 5 OrderItems, stressing deep object graph traversal.

## 📊 Benchmark Results

*Sample results (your numbers will vary based on hardware and SDK version):*

| Mapper | Mean (ns) | Error (ns) | StdDev (ns) | Memory (B) |
|--------|-----------|------------|-------------|------------|
| **Mapperly** | 45.2 | ±2.1 | 2.5 | 48 |
| **FusionMapper** | 46.8 | ±2.4 | 2.8 | 48 |
| **Mapster** | 121.8 | ±4.3 | 5.1 | 128 |
| **AutoMapper** | 348.7 | ±12.5 | 14.2 | 512 |

> ⚠️ **Note**: These are illustrative placeholder values. Run the benchmarks on your machine to get actual numbers.

## 🤔 Key Concepts

### Reflection vs Configuration vs Source Generation

| Concept | AutoMapper | Mapster | Mapperly | FusionMapper |
|---------|------------|---------|----------|--------------|
| **Mechanism** | Runtime reflection + compiled expressions | Configuration + runtime compilation | IL generation at compile-time | Source generation + C# interceptors |
| **Startup Cost** | High (scan assemblies, build mappings) | Medium (compile mappings on first use) | None (code already generated) | None (code already generated) |
| **Per-Call Overhead** | Medium (invoke expression) | Low (invoke compiled delegate) | Minimal (direct method call) | Minimal (call site rewritten to generated method) |
| **Memory Footprint** | Higher (expression trees) | Moderate (compiled delegates) | Minimal (no runtime metadata) | Minimal (no runtime metadata) |
| **Migration Effort** | Low (convention-based) | Low-Medium (configuration) | Medium (write/CQ-mapped classes) | Low (convention-based, zero configuration) |

#### When to Use Which?

- **Choose AutoMapper** if you need rapid development, complex custom transformations, or are working with a legacy codebase that already uses it.
- **Choose Mapster** if you want better performance without abandoning configuration flexibility, or if you target frameworks without source generator support.
- **Choose Mapperly** if you need maximum performance and minimal allocations, are on .NET 10+, and are okay with writing explicit mapper classes.
- **Choose FusionMapper** if you want AutoMapper-style conventions with zero configuration (no profiles, no mapper classes) plus source-generated performance, on .NET 8+.

## 🏷️ Technologies Used

| Technology | Version | Purpose |
|------------|---------|---------|
| .NET | 10.0 | Target framework |
| C# | 12.0+ | Language |
| BenchmarkDotNet | 0.15.8 | Benchmarking engine |
| AutoMapper | 16.1.1 | Reflection-based object mapper |
| Mapster | 10.0.6 | Configuration-based object mapper |
| Riok.Mapperly | 4.3.1 | Source-generated object mapper |
| FusionMapper | 1.2.0 | Zero-configuration source-generated object mapper |

## 📚 References

- [BenchmarkDotNet Documentation](https://benchmarkdotnet.org/)
- [AutoMapper Official Site](https://automapper.org/)
- [Mapster GitHub Repository](https://github.com/MapsterMapper/Mapster)
- [Riok.Mapperly GitHub](https://github.com/riok/mapperly)
- [FusionMapper GitHub](https://github.com/gandjustas/FusionMapper)

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

## 🔗 Connect with CodingDroplets

| Platform | Link |
|----------|------|
| 🌐 Website | https://codingdroplets.com/ |
| 📺 YouTube | https://www.youtube.com/@CodingDroplets |
| 🎁 Patreon | https://www.patreon.com/CodingDroplets |
| ☕ Buy Me a Coffee | https://buymeacoffee.com/codingdroplets |
| 💻 GitHub | http://github.com/codingdroplets/ |

> **Want more samples like this?** [Support us on Patreon](https://www.patreon.com/CodingDroplets) or [buy us a coffee ☕](https://buymeacoffee.com/codingdroplets) — every bit helps keep the content coming!

## 📖 Read the full guide

📖 Read the full guide: [AutoMapper vs Mapster vs Mapperly in .NET](https://codingdroplets.com/automapper-vs-mapster-vs-mapperly-dotnet-2026)
