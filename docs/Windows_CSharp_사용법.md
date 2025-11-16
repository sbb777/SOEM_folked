# SOEM Windows C# 사용 가이드

## 목차
1. [개요](#개요)
2. [시스템 요구사항](#시스템-요구사항)
3. [개발 환경 설정](#개발-환경-설정)
4. [P/Invoke를 통한 SOEM 연동](#pinvoke를-통한-soem-연동)
5. [C# 래퍼 클래스 구현](#c-래퍼-클래스-구현)
6. [예제 코드](#예제-코드)
7. [고급 기능](#고급-기능)
8. [디버깅 및 문제 해결](#디버깅-및-문제-해결)

---

## 개요

SOEM(Simple Open EtherCAT Master)은 C 언어로 작성된 라이브러리이지만, C#의 P/Invoke 기능을 사용하여 Windows 환경에서 .NET 애플리케이션과 통합할 수 있습니다.

### 주요 특징
- **관리 코드 통합**: C# .NET에서 SOEM 네이티브 라이브러리 호출
- **타입 안전성**: C# 강력한 타입 시스템 활용
- **비동기 지원**: async/await 패턴으로 EtherCAT 통신
- **GUI 통합**: WPF, WinForms, UWP 애플리케이션 지원
- **이벤트 기반**: C# 이벤트 모델로 슬레이브 상태 모니터링

---

## 시스템 요구사항

### 하드웨어
- **CPU**: Intel/AMD x64 또는 ARM64
- **RAM**: 최소 4GB (권장 8GB 이상)
- **네트워크**: 이더넷 어댑터 (Gigabit 권장)

### 소프트웨어
- **운영체제**: Windows 10/11 (64-bit)
- **개발 환경**:
  - Visual Studio 2019/2022 (Community 이상)
  - .NET 6.0/7.0/8.0 또는 .NET Framework 4.7.2+
- **필수 라이브러리**:
  - WinPcap 4.1.3 또는 Npcap (WinPcap 호환 모드)
  - Microsoft Visual C++ Redistributable

### 네트워크 어댑터 요구사항
- **드라이버**: WinPcap/Npcap 지원
- **속도**: 100Mbps 이상 권장
- **프로미스큐어스 모드**: 지원 필수

---

## 개발 환경 설정

### 1. WinPcap 또는 Npcap 설치

#### Npcap 설치 (권장)
```powershell
# Npcap 다운로드 및 설치
# https://npcap.com/#download

# 설치 시 옵션:
# ✓ Install Npcap in WinPcap API-compatible Mode
# ✓ Support raw 802.11 traffic (optional)
```

#### 설치 확인
```powershell
# PowerShell에서 확인
Get-Service npcap
# 또는
Get-WmiObject Win32_SystemDriver | Where-Object {$_.Name -eq "npcap"}
```

### 2. SOEM 라이브러리 빌드

#### 2.1 CMake를 사용한 빌드

```powershell
# Git 저장소 클론
git clone https://github.com/OpenEtherCATsociety/SOEM.git
cd SOEM

# 빌드 디렉토리 생성
mkdir build
cd build

# CMake 구성 (64-bit)
cmake .. -G "Visual Studio 17 2022" -A x64

# 빌드
cmake --build . --config Release

# 출력:
# - build/Release/soem.lib
# - build/Release/soem.dll (동적 라이브러리로 빌드한 경우)
```

#### 2.2 DLL 빌드를 위한 CMakeLists.txt 수정

SOEM을 DLL로 빌드하려면 `CMakeLists.txt` 수정:

```cmake
# CMakeLists.txt
option(BUILD_SHARED_LIBS "Build shared libraries" ON)

# 또는 명령줄에서:
cmake .. -G "Visual Studio 17 2022" -A x64 -DBUILD_SHARED_LIBS=ON
```

### 3. Visual Studio 프로젝트 설정

#### 3.1 새 C# 프로젝트 생성

```xml
<!-- .csproj 파일 -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net8.0</TargetFramework>
    <Platforms>x64</Platforms>
    <AllowUnsafeBlocks>true</AllowUnsafeBlocks>
    <Nullable>enable</Nullable>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="System.Runtime.InteropServices" Version="4.3.0" />
  </ItemGroup>

  <ItemGroup>
    <!-- SOEM DLL 복사 -->
    <None Update="soem.dll">
      <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
    </None>
  </ItemGroup>
</Project>
```

#### 3.2 프로젝트 구조

```
EtherCATMaster/
├── EtherCATMaster.csproj
├── NativeLibraries/
│   ├── x64/
│   │   ├── soem.dll
│   │   └── wpcap.dll
│   └── x86/
│       ├── soem.dll
│       └── wpcap.dll
├── Interop/
│   ├── SoemNative.cs          // P/Invoke 선언
│   ├── EtherCATTypes.cs       // 구조체 정의
│   └── EtherCATConstants.cs   // 상수 정의
├── Wrappers/
│   ├── EtherCATMaster.cs      // 고수준 래퍼
│   ├── EtherCATSlave.cs       // 슬레이브 래퍼
│   └── ProcessDataImage.cs    // PDO 매핑
├── Examples/
│   ├── SimpleTest.cs
│   └── CoEExample.cs
└── Program.cs
```

---

## P/Invoke를 통한 SOEM 연동

### 1. 네이티브 타입 정의

#### EtherCATTypes.cs

```csharp
using System;
using System.Runtime.InteropServices;

namespace EtherCATMaster.Interop
{
    // 기본 타입 정의
    using uint8 = Byte;
    using uint16 = UInt16;
    using uint32 = UInt32;
    using int32 = Int32;
    using uint64 = UInt64;

    /// <summary>
    /// EtherCAT 슬레이브 상태
    /// </summary>
    public enum EcState : uint16
    {
        EC_STATE_NONE = 0x00,
        EC_STATE_INIT = 0x01,
        EC_STATE_PRE_OP = 0x02,
        EC_STATE_BOOT = 0x03,
        EC_STATE_SAFE_OP = 0x04,
        EC_STATE_OPERATIONAL = 0x08,
        EC_STATE_ACK = 0x10,
        EC_STATE_ERROR = 0x10
    }

    /// <summary>
    /// EtherCAT 버퍼 상태
    /// </summary>
    public enum EcBufState : int
    {
        EC_BUF_EMPTY = 0,
        EC_BUF_ALLOC = 1,
        EC_BUF_RCVD = 2,
        EC_BUF_COMPLETE = 3
    }

    /// <summary>
    /// ec_slavet 구조체 (일부)
    /// </summary>
    [StructLayout(LayoutKind.Sequential, CharSet = CharSet.Ansi)]
    public unsafe struct EcSlave
    {
        public uint16 state;
        public uint16 ALstatuscode;
        public uint16 configadr;
        public uint16 aliasadr;

        [MarshalAs(UnmanagedType.ByValArray, SizeConst = 41)]
        public byte[] name;

        public uint8 eep_man;
        public uint32 eep_id;
        public uint32 eep_rev;

        public uint16 Obits;
        public uint32 Obytes;
        public IntPtr outputs;  // uint8*

        public uint16 Ibits;
        public uint32 Ibytes;
        public IntPtr inputs;   // uint8*

        public uint8 hasdc;
        public uint8 ptype;
        public uint8 topology;
        public uint8 activeports;

        // ... 추가 필드는 필요에 따라 정의
    }

    /// <summary>
    /// ec_groupt 구조체
    /// </summary>
    [StructLayout(LayoutKind.Sequential)]
    public struct EcGroup
    {
        public uint32 logstartaddr;
        public uint32 Obytes;
        public IntPtr outputs;      // uint8*
        public uint32 Ibytes;
        public IntPtr inputs;       // uint8*
        public uint8 hasdc;
        public uint16 DCnext;
        public uint16 Ebuscurrent;
        public uint8 blockLRW;
        public uint16 nsegments;
        public uint32 outputsWKC;
        public uint32 inputsWKC;
        public uint8 docheckstate;
        public uint32 IOsegment_size;

        // ... 추가 필드
    }

    /// <summary>
    /// ODlist (Object Dictionary List) 구조체
    /// </summary>
    [StructLayout(LayoutKind.Sequential)]
    public struct EcODlist
    {
        public uint16 Slave;
        public uint16 Entries;
        public IntPtr Index;        // uint16*
        public IntPtr DataType;     // uint16*
        public IntPtr ObjectCode;   // uint8*
        public IntPtr MaxSub;       // uint8*
        public IntPtr Name;         // char*
    }

    /// <summary>
    /// OElist (Object Entry List) 구조체
    /// </summary>
    [StructLayout(LayoutKind.Sequential)]
    public struct EcOElist
    {
        public uint16 Entries;
        public IntPtr ValueInfo;    // uint8*
        public IntPtr DataType;     // uint16*
        public IntPtr BitLength;    // uint16*
        public IntPtr ObjAccess;    // uint16*
        public IntPtr Name;         // char*
    }
}
```

### 2. P/Invoke 선언

#### SoemNative.cs

```csharp
using System;
using System.Runtime.InteropServices;

namespace EtherCATMaster.Interop
{
    /// <summary>
    /// SOEM 네이티브 함수 P/Invoke 선언
    /// </summary>
    public static class SoemNative
    {
        private const string DllName = "soem.dll";

        #region 기본 초기화 및 설정

        /// <summary>
        /// EtherCAT 마스터 초기화
        /// </summary>
        [DllImport(DllName, CallingConvention = CallingConvention.Cdecl)]
        public static extern int ec_init([MarshalAs(UnmanagedType.LPStr)] string ifname);

        /// <summary>
        /// EtherCAT 마스터 종료
        /// </summary>
        [DllImport(DllName, CallingConvention = CallingConvention.Cdecl)]
        public static extern void ec_close();

        /// <summary>
        /// 슬레이브 찾기 및 자동 설정
        /// </summary>
        [DllImport(DllName, CallingConvention = CallingConvention.Cdecl)]
        public static extern int ec_config_init(byte usetable);

        /// <summary>
        /// PDO 매핑 설정
        /// </summary>
        [DllImport(DllName, CallingConvention = CallingConvention.Cdecl)]
        public static extern int ec_config_map(IntPtr pIOmap);

        /// <summary>
        /// 분산 클럭 설정
        /// </summary>
        [DllImport(DllName, CallingConvention = CallingConvention.Cdecl)]
        public static extern void ec_configdc();

        #endregion

        #region 상태 관리

        /// <summary>
        /// 슬레이브 상태 변경 요청
        /// </summary>
        [DllImport(DllName, CallingConvention = CallingConvention.Cdecl)]
        public static extern int ec_writestate(ushort slave);

        /// <summary>
        /// 슬레이브 상태 읽기
        /// </summary>
        [DllImport(DllName, CallingConvention = CallingConvention.Cdecl)]
        public static extern int ec_readstate();

        /// <summary>
        /// 슬레이브 상태 확인 (타임아웃 포함)
        /// </summary>
        [DllImport(DllName, CallingConvention = CallingConvention.Cdecl)]
        public static extern int ec_statecheck(ushort slave, ushort reqstate, int timeout);

        #endregion

        #region 프로세스 데이터 통신

        /// <summary>
        /// 프로세스 데이터 전송
        /// </summary>
        [DllImport(DllName, CallingConvention = CallingConvention.Cdecl)]
        public static extern int ec_send_processdata();

        /// <summary>
        /// 프로세스 데이터 수신
        /// </summary>
        [DllImport(DllName, CallingConvention = CallingConvention.Cdecl)]
        public static extern int ec_receive_processdata(int timeout);

        /// <summary>
        /// 오버랩 프로세스 데이터 전송/수신
        /// </summary>
        [DllImport(DllName, CallingConvention = CallingConvention.Cdecl)]
        public static extern int ec_send_overlap_processdata();

        [DllImport(DllName, CallingConvention = CallingConvention.Cdecl)]
        public static extern int ec_receive_overlap_processdata(int timeout);

        #endregion

        #region CoE (CANopen over EtherCAT)

        /// <summary>
        /// SDO 읽기
        /// </summary>
        [DllImport(DllName, CallingConvention = CallingConvention.Cdecl)]
        public static extern int ec_SDOread(
            ushort slave,
            ushort index,
            byte subindex,
            byte CA,
            ref int psize,
            IntPtr p,
            int timeout);

        /// <summary>
        /// SDO 쓰기
        /// </summary>
        [DllImport(DllName, CallingConvention = CallingConvention.Cdecl)]
        public static extern int ec_SDOwrite(
            ushort slave,
            ushort index,
            byte subindex,
            byte CA,
            int psize,
            IntPtr p,
            int timeout);

        /// <summary>
        /// Object Dictionary 읽기
        /// </summary>
        [DllImport(DllName, CallingConvention = CallingConvention.Cdecl)]
        public static extern int ec_readODlist(ushort slave, ref EcODlist pODlist);

        /// <summary>
        /// Object Entry 읽기
        /// </summary>
        [DllImport(DllName, CallingConvention = CallingConvention.Cdecl)]
        public static extern int ec_readOE(
            ushort item,
            ref EcODlist pODlist,
            ref EcOElist pOElist);

        #endregion

        #region FoE (File over EtherCAT)

        /// <summary>
        /// 파일 읽기
        /// </summary>
        [DllImport(DllName, CallingConvention = CallingConvention.Cdecl)]
        public static extern int ec_FOEread(
            ushort slave,
            [MarshalAs(UnmanagedType.LPStr)] string filename,
            uint password,
            ref int psize,
            IntPtr p,
            int timeout);

        /// <summary>
        /// 파일 쓰기
        /// </summary>
        [DllImport(DllName, CallingConvention = CallingConvention.Cdecl)]
        public static extern int ec_FOEwrite(
            ushort slave,
            [MarshalAs(UnmanagedType.LPStr)] string filename,
            uint password,
            int psize,
            IntPtr p,
            int timeout);

        #endregion

        #region 슬레이브 복구

        /// <summary>
        /// 슬레이브 재설정
        /// </summary>
        [DllImport(DllName, CallingConvention = CallingConvention.Cdecl)]
        public static extern int ec_reconfig_slave(ushort slave, int timeout);

        /// <summary>
        /// 슬레이브 복구
        /// </summary>
        [DllImport(DllName, CallingConvention = CallingConvention.Cdecl)]
        public static extern int ec_recover_slave(ushort slave, int timeout);

        #endregion

        #region 전역 변수 접근

        /// <summary>
        /// ec_slave 배열 접근
        /// </summary>
        [DllImport(DllName, CallingConvention = CallingConvention.Cdecl)]
        public static extern IntPtr ec_slave_ptr(int index);

        /// <summary>
        /// ec_slavecount 접근
        /// </summary>
        [DllImport(DllName, CallingConvention = CallingConvention.Cdecl)]
        public static extern int ec_slavecount_get();

        /// <summary>
        /// ec_group 배열 접근
        /// </summary>
        [DllImport(DllName, CallingConvention = CallingConvention.Cdecl)]
        public static extern IntPtr ec_group_ptr(int index);

        #endregion

        #region 유틸리티

        /// <summary>
        /// 네트워크 어댑터 목록 가져오기
        /// </summary>
        [DllImport(DllName, CallingConvention = CallingConvention.Cdecl)]
        public static extern IntPtr ec_find_adapters();

        /// <summary>
        /// 어댑터 목록 메모리 해제
        /// </summary>
        [DllImport(DllName, CallingConvention = CallingConvention.Cdecl)]
        public static extern void ec_free_adapters(IntPtr adapter);

        /// <summary>
        /// 에러 문자열 가져오기
        /// </summary>
        [DllImport(DllName, CallingConvention = CallingConvention.Cdecl)]
        public static extern IntPtr ec_elist2string();

        /// <summary>
        /// AL 상태 코드를 문자열로 변환
        /// </summary>
        [DllImport(DllName, CallingConvention = CallingConvention.Cdecl)]
        public static extern IntPtr ec_ALstatuscode2string(ushort ALstatuscode);

        #endregion
    }
}
```

### 3. 상수 정의

#### EtherCATConstants.cs

```csharp
namespace EtherCATMaster.Interop
{
    /// <summary>
    /// EtherCAT 상수 정의
    /// </summary>
    public static class EcConstants
    {
        // 최대값
        public const int EC_MAXSLAVE = 200;
        public const int EC_MAXGROUP = 2;
        public const int EC_MAXBUF = 16;
        public const int EC_MAXMBX = 1486;
        public const int EC_MAXEEPBITMAP = 128;
        public const int EC_MAXEEPBUF = EC_MAXEEPBITMAP * 32;

        // 타임아웃 (마이크로초)
        public const int EC_TIMEOUTRET = 2000;
        public const int EC_TIMEOUTRET3 = 3000;
        public const int EC_TIMEOUTSAFE = 20000;
        public const int EC_TIMEOUTSTATE = 2000000;
        public const int EC_TIMEOUTEEP = 20000;
        public const int EC_TIMEOUTSCM = 200000;

        // 타임아웃 (밀리초, C#용)
        public const int EC_TIMEOUTRET_MS = EC_TIMEOUTRET / 1000;
        public const int EC_TIMEOUTSTATE_MS = EC_TIMEOUTSTATE / 1000;
        public const int EC_TIMEOUTEEP_MS = EC_TIMEOUTEEP / 1000;

        // 프레임 타입
        public const int EC_ECATTYPE = 0x1000;
        public const int EC_BUFSIZE = EC_MAXBUF;
        public const int EC_HEADERSIZE = 14;

        // CoE
        public const int ECT_SDO_SMCOMMTYPE = 0x1C00;
        public const int ECT_SDO_PDOASSIGN = 0x1C10;

        // 기타
        public const int EC_FIRSTDCDID = 1;
        public const int EC_MAXEEPDO = 512;
    }
}
```

---

## C# 래퍼 클래스 구현

### 1. EtherCAT 마스터 래퍼

#### EtherCATMaster.cs

```csharp
using System;
using System.Collections.Generic;
using System.Runtime.InteropServices;
using System.Text;
using System.Threading;
using System.Threading.Tasks;
using EtherCATMaster.Interop;

namespace EtherCATMaster.Wrappers
{
    /// <summary>
    /// EtherCAT 마스터 고수준 래퍼 클래스
    /// </summary>
    public class EtherCATMaster : IDisposable
    {
        private bool _disposed = false;
        private bool _initialized = false;
        private byte[] _ioMap;
        private GCHandle _ioMapHandle;
        private List<EtherCATSlave> _slaves;
        private CancellationTokenSource? _cyclicCts;
        private Task? _cyclicTask;

        /// <summary>
        /// 슬레이브 수
        /// </summary>
        public int SlaveCount { get; private set; }

        /// <summary>
        /// 슬레이브 목록
        /// </summary>
        public IReadOnlyList<EtherCATSlave> Slaves => _slaves.AsReadOnly();

        /// <summary>
        /// 예상 Working Counter
        /// </summary>
        public int ExpectedWKC { get; private set; }

        /// <summary>
        /// 현재 Working Counter
        /// </summary>
        public int CurrentWKC { get; private set; }

        /// <summary>
        /// 마스터 상태
        /// </summary>
        public bool IsOperational { get; private set; }

        /// <summary>
        /// 사이클 시간 (마이크로초)
        /// </summary>
        public int CycleTime { get; set; } = 1000; // 기본 1ms

        /// <summary>
        /// 상태 변경 이벤트
        /// </summary>
        public event EventHandler<StateChangedEventArgs>? StateChanged;

        /// <summary>
        /// WKC 오류 이벤트
        /// </summary>
        public event EventHandler<WkcErrorEventArgs>? WkcError;

        /// <summary>
        /// 생성자
        /// </summary>
        public EtherCATMaster()
        {
            _ioMap = new byte[4096];
            _ioMapHandle = GCHandle.Alloc(_ioMap, GCHandleType.Pinned);
            _slaves = new List<EtherCATSlave>();
        }

        /// <summary>
        /// 네트워크 어댑터 목록 가져오기
        /// </summary>
        public static List<NetworkAdapter> GetAdapters()
        {
            var adapters = new List<NetworkAdapter>();
            IntPtr adapterPtr = SoemNative.ec_find_adapters();

            if (adapterPtr != IntPtr.Zero)
            {
                try
                {
                    // ec_adaptert 구조체 파싱
                    IntPtr current = adapterPtr;
                    while (current != IntPtr.Zero)
                    {
                        // 구조체 읽기 (실제 ec_adaptert 정의에 따라 조정 필요)
                        var name = Marshal.PtrToStringAnsi(current);
                        if (!string.IsNullOrEmpty(name))
                        {
                            adapters.Add(new NetworkAdapter { Name = name });
                        }

                        // 다음 어댑터로 이동 (링크드 리스트 구조)
                        current = Marshal.ReadIntPtr(current, IntPtr.Size);
                    }
                }
                finally
                {
                    SoemNative.ec_free_adapters(adapterPtr);
                }
            }

            return adapters;
        }

        /// <summary>
        /// EtherCAT 마스터 초기화
        /// </summary>
        public bool Initialize(string networkAdapter)
        {
            if (_initialized)
                throw new InvalidOperationException("Already initialized");

            int result = SoemNative.ec_init(networkAdapter);
            if (result <= 0)
                return false;

            _initialized = true;
            return true;
        }

        /// <summary>
        /// 슬레이브 검색 및 설정
        /// </summary>
        public bool ConfigureSlaves()
        {
            if (!_initialized)
                throw new InvalidOperationException("Not initialized");

            // 슬레이브 찾기
            SlaveCount = SoemNative.ec_config_init(0);
            if (SlaveCount <= 0)
                return false;

            // PDO 매핑
            int wkc = SoemNative.ec_config_map(_ioMapHandle.AddrOfPinnedObject());
            if (wkc <= 0)
                return false;

            // 분산 클럭 설정
            SoemNative.ec_configdc();

            // 슬레이브 래퍼 객체 생성
            _slaves.Clear();
            for (int i = 1; i <= SlaveCount; i++)
            {
                _slaves.Add(new EtherCATSlave(this, i));
            }

            // ExpectedWKC 계산
            var group0Ptr = SoemNative.ec_group_ptr(0);
            if (group0Ptr != IntPtr.Zero)
            {
                var group0 = Marshal.PtrToStructure<EcGroup>(group0Ptr);
                ExpectedWKC = (int)((group0.outputsWKC * 2) + group0.inputsWKC);
            }

            return true;
        }

        /// <summary>
        /// OPERATIONAL 상태로 전환
        /// </summary>
        public bool SetOperational(int timeout = 2000)
        {
            if (!_initialized || SlaveCount == 0)
                return false;

            // SAFE_OP 상태로 전환
            SoemNative.ec_statecheck(0, (ushort)EcState.EC_STATE_SAFE_OP,
                                     EcConstants.EC_TIMEOUTSTATE);

            // 슬레이브 상태 읽기
            SoemNative.ec_readstate();

            // 모든 슬레이브를 OPERATIONAL 상태로 요청
            var slave0Ptr = SoemNative.ec_slave_ptr(0);
            if (slave0Ptr != IntPtr.Zero)
            {
                unsafe
                {
                    var slave0 = (EcSlave*)slave0Ptr;
                    slave0->state = (ushort)EcState.EC_STATE_OPERATIONAL;
                }
            }

            // 초기 프로세스 데이터 전송
            SoemNative.ec_send_processdata();
            CurrentWKC = SoemNative.ec_receive_processdata(EcConstants.EC_TIMEOUTRET);

            // 상태 쓰기
            SoemNative.ec_writestate(0);

            // 상태 확인
            int retries = timeout / 50;
            for (int i = 0; i < retries; i++)
            {
                SoemNative.ec_send_processdata();
                CurrentWKC = SoemNative.ec_receive_processdata(EcConstants.EC_TIMEOUTRET);

                int state = SoemNative.ec_statecheck(0,
                    (ushort)EcState.EC_STATE_OPERATIONAL, 50000);

                if (state == (int)EcState.EC_STATE_OPERATIONAL)
                {
                    IsOperational = true;
                    OnStateChanged(new StateChangedEventArgs(EcState.EC_STATE_OPERATIONAL));
                    return true;
                }

                Thread.Sleep(50);
            }

            return false;
        }

        /// <summary>
        /// 순환 프로세스 데이터 통신 시작
        /// </summary>
        public void StartCyclicCommunication()
        {
            if (!IsOperational)
                throw new InvalidOperationException("Not in operational state");

            if (_cyclicTask != null)
                throw new InvalidOperationException("Cyclic communication already running");

            _cyclicCts = new CancellationTokenSource();
            _cyclicTask = Task.Run(() => CyclicWorker(_cyclicCts.Token), _cyclicCts.Token);
        }

        /// <summary>
        /// 순환 프로세스 데이터 통신 중지
        /// </summary>
        public void StopCyclicCommunication()
        {
            _cyclicCts?.Cancel();
            _cyclicTask?.Wait(5000);
            _cyclicTask = null;
            _cyclicCts?.Dispose();
            _cyclicCts = null;
        }

        /// <summary>
        /// 순환 통신 워커
        /// </summary>
        private void CyclicWorker(CancellationToken ct)
        {
            var sw = System.Diagnostics.Stopwatch.StartNew();

            while (!ct.IsCancellationRequested && IsOperational)
            {
                long startTicks = sw.ElapsedTicks;

                // 프로세스 데이터 전송/수신
                SoemNative.ec_send_processdata();
                CurrentWKC = SoemNative.ec_receive_processdata(EcConstants.EC_TIMEOUTRET);

                // WKC 검증
                if (CurrentWKC < ExpectedWKC)
                {
                    OnWkcError(new WkcErrorEventArgs(ExpectedWKC, CurrentWKC));
                }

                // 사이클 타이밍
                long elapsedUs = (sw.ElapsedTicks - startTicks) * 1000000 /
                                 System.Diagnostics.Stopwatch.Frequency;
                int sleepTime = (int)(CycleTime - elapsedUs);

                if (sleepTime > 0)
                {
                    Thread.Sleep(sleepTime / 1000); // ms로 변환
                }
            }
        }

        /// <summary>
        /// 단일 프로세스 데이터 교환 (수동 모드)
        /// </summary>
        public int ExchangeProcessData()
        {
            SoemNative.ec_send_processdata();
            CurrentWKC = SoemNative.ec_receive_processdata(EcConstants.EC_TIMEOUTRET);
            return CurrentWKC;
        }

        /// <summary>
        /// INIT 상태로 전환
        /// </summary>
        public void SetInit()
        {
            if (!_initialized)
                return;

            var slave0Ptr = SoemNative.ec_slave_ptr(0);
            if (slave0Ptr != IntPtr.Zero)
            {
                unsafe
                {
                    var slave0 = (EcSlave*)slave0Ptr;
                    slave0->state = (ushort)EcState.EC_STATE_INIT;
                }
            }

            SoemNative.ec_writestate(0);
            IsOperational = false;
            OnStateChanged(new StateChangedEventArgs(EcState.EC_STATE_INIT));
        }

        /// <summary>
        /// 이벤트 발생: 상태 변경
        /// </summary>
        protected virtual void OnStateChanged(StateChangedEventArgs e)
        {
            StateChanged?.Invoke(this, e);
        }

        /// <summary>
        /// 이벤트 발생: WKC 오류
        /// </summary>
        protected virtual void OnWkcError(WkcErrorEventArgs e)
        {
            WkcError?.Invoke(this, e);
        }

        /// <summary>
        /// 리소스 해제
        /// </summary>
        public void Dispose()
        {
            Dispose(true);
            GC.SuppressFinalize(this);
        }

        protected virtual void Dispose(bool disposing)
        {
            if (_disposed)
                return;

            if (disposing)
            {
                // 관리 리소스 해제
                StopCyclicCommunication();
            }

            // 비관리 리소스 해제
            if (_initialized)
            {
                SetInit();
                SoemNative.ec_close();
                _initialized = false;
            }

            if (_ioMapHandle.IsAllocated)
            {
                _ioMapHandle.Free();
            }

            _disposed = true;
        }

        ~EtherCATMaster()
        {
            Dispose(false);
        }
    }

    /// <summary>
    /// 네트워크 어댑터 정보
    /// </summary>
    public class NetworkAdapter
    {
        public string Name { get; set; } = string.Empty;
        public string Description { get; set; } = string.Empty;
    }

    /// <summary>
    /// 상태 변경 이벤트 인자
    /// </summary>
    public class StateChangedEventArgs : EventArgs
    {
        public EcState NewState { get; }

        public StateChangedEventArgs(EcState newState)
        {
            NewState = newState;
        }
    }

    /// <summary>
    /// WKC 오류 이벤트 인자
    /// </summary>
    public class WkcErrorEventArgs : EventArgs
    {
        public int Expected { get; }
        public int Actual { get; }

        public WkcErrorEventArgs(int expected, int actual)
        {
            Expected = expected;
            Actual = actual;
        }
    }
}
```

### 2. EtherCAT 슬레이브 래퍼

#### EtherCATSlave.cs

```csharp
using System;
using System.Runtime.InteropServices;
using System.Text;
using EtherCATMaster.Interop;

namespace EtherCATMaster.Wrappers
{
    /// <summary>
    /// EtherCAT 슬레이브 래퍼 클래스
    /// </summary>
    public class EtherCATSlave
    {
        private readonly EtherCATMaster _master;
        private readonly int _slaveIndex;

        /// <summary>
        /// 슬레이브 인덱스
        /// </summary>
        public int Index => _slaveIndex;

        /// <summary>
        /// 슬레이브 이름
        /// </summary>
        public string Name { get; private set; } = string.Empty;

        /// <summary>
        /// 현재 상태
        /// </summary>
        public EcState State { get; private set; }

        /// <summary>
        /// AL 상태 코드
        /// </summary>
        public ushort ALStatusCode { get; private set; }

        /// <summary>
        /// 제조사 ID
        /// </summary>
        public uint ManufacturerId { get; private set; }

        /// <summary>
        /// 제품 코드
        /// </summary>
        public uint ProductCode { get; private set; }

        /// <summary>
        /// 리비전 번호
        /// </summary>
        public uint RevisionNumber { get; private set; }

        /// <summary>
        /// 출력 데이터 크기 (bytes)
        /// </summary>
        public uint OutputBytes { get; private set; }

        /// <summary>
        /// 입력 데이터 크기 (bytes)
        /// </summary>
        public uint InputBytes { get; private set; }

        /// <summary>
        /// 생성자
        /// </summary>
        internal EtherCATSlave(EtherCATMaster master, int slaveIndex)
        {
            _master = master;
            _slaveIndex = slaveIndex;
            UpdateInfo();
        }

        /// <summary>
        /// 슬레이브 정보 업데이트
        /// </summary>
        public void UpdateInfo()
        {
            IntPtr slavePtr = SoemNative.ec_slave_ptr(_slaveIndex);
            if (slavePtr == IntPtr.Zero)
                return;

            unsafe
            {
                var slave = (EcSlave*)slavePtr;

                State = (EcState)slave->state;
                ALStatusCode = slave->ALstatuscode;
                ManufacturerId = slave->eep_id;
                ProductCode = slave->eep_id;
                RevisionNumber = slave->eep_rev;
                OutputBytes = slave->Obytes;
                InputBytes = slave->Ibytes;

                // 이름 변환
                Name = Encoding.ASCII.GetString(slave->name).TrimEnd('\0');
            }
        }

        /// <summary>
        /// 출력 데이터 읽기
        /// </summary>
        public byte[] ReadOutputs()
        {
            IntPtr slavePtr = SoemNative.ec_slave_ptr(_slaveIndex);
            if (slavePtr == IntPtr.Zero || OutputBytes == 0)
                return Array.Empty<byte>();

            unsafe
            {
                var slave = (EcSlave*)slavePtr;
                byte[] data = new byte[OutputBytes];
                Marshal.Copy(slave->outputs, data, 0, (int)OutputBytes);
                return data;
            }
        }

        /// <summary>
        /// 입력 데이터 읽기
        /// </summary>
        public byte[] ReadInputs()
        {
            IntPtr slavePtr = SoemNative.ec_slave_ptr(_slaveIndex);
            if (slavePtr == IntPtr.Zero || InputBytes == 0)
                return Array.Empty<byte>();

            unsafe
            {
                var slave = (EcSlave*)slavePtr;
                byte[] data = new byte[InputBytes];
                Marshal.Copy(slave->inputs, data, 0, (int)InputBytes);
                return data;
            }
        }

        /// <summary>
        /// 출력 데이터 쓰기
        /// </summary>
        public void WriteOutputs(byte[] data)
        {
            if (data == null || data.Length > OutputBytes)
                throw new ArgumentException("Invalid data size");

            IntPtr slavePtr = SoemNative.ec_slave_ptr(_slaveIndex);
            if (slavePtr == IntPtr.Zero)
                return;

            unsafe
            {
                var slave = (EcSlave*)slavePtr;
                Marshal.Copy(data, 0, slave->outputs, data.Length);
            }
        }

        /// <summary>
        /// SDO 읽기 (제네릭)
        /// </summary>
        public T ReadSDO<T>(ushort index, byte subindex) where T : struct
        {
            int size = Marshal.SizeOf<T>();
            IntPtr buffer = Marshal.AllocHGlobal(size);

            try
            {
                int result = SoemNative.ec_SDOread(
                    (ushort)_slaveIndex, index, subindex, 0,
                    ref size, buffer, EcConstants.EC_TIMEOUTRXM);

                if (result <= 0)
                    throw new InvalidOperationException($"SDO read failed: {result}");

                return Marshal.PtrToStructure<T>(buffer);
            }
            finally
            {
                Marshal.FreeHGlobal(buffer);
            }
        }

        /// <summary>
        /// SDO 쓰기 (제네릭)
        /// </summary>
        public void WriteSDO<T>(ushort index, byte subindex, T value) where T : struct
        {
            int size = Marshal.SizeOf<T>();
            IntPtr buffer = Marshal.AllocHGlobal(size);

            try
            {
                Marshal.StructureToPtr(value, buffer, false);

                int result = SoemNative.ec_SDOwrite(
                    (ushort)_slaveIndex, index, subindex, 0,
                    size, buffer, EcConstants.EC_TIMEOUTRXM);

                if (result <= 0)
                    throw new InvalidOperationException($"SDO write failed: {result}");
            }
            finally
            {
                Marshal.FreeHGlobal(buffer);
            }
        }

        /// <summary>
        /// 슬레이브 재설정
        /// </summary>
        public bool Reconfigure(int timeout = 500)
        {
            int result = SoemNative.ec_reconfig_slave((ushort)_slaveIndex, timeout * 1000);
            if (result > 0)
            {
                UpdateInfo();
                return true;
            }
            return false;
        }

        /// <summary>
        /// 슬레이브 복구
        /// </summary>
        public bool Recover(int timeout = 500)
        {
            int result = SoemNative.ec_recover_slave((ushort)_slaveIndex, timeout * 1000);
            if (result > 0)
            {
                UpdateInfo();
                return true;
            }
            return false;
        }

        public override string ToString()
        {
            return $"Slave {Index}: {Name} (0x{ManufacturerId:X}:0x{ProductCode:X})";
        }
    }
}
```

---

## 예제 코드

### 1. 기본 사용 예제

```csharp
using System;
using EtherCATMaster.Wrappers;

class Program
{
    static void Main(string[] args)
    {
        using var master = new EtherCATMaster();

        // 네트워크 어댑터 목록 출력
        var adapters = EtherCATMaster.GetAdapters();
        Console.WriteLine("Available network adapters:");
        foreach (var adapter in adapters)
        {
            Console.WriteLine($"  - {adapter.Name}");
        }

        if (adapters.Count == 0)
        {
            Console.WriteLine("No adapters found!");
            return;
        }

        // 첫 번째 어댑터로 초기화
        string adapterName = adapters[0].Name;
        Console.WriteLine($"\nInitializing with adapter: {adapterName}");

        if (!master.Initialize(adapterName))
        {
            Console.WriteLine("Failed to initialize EtherCAT master");
            return;
        }

        Console.WriteLine("EtherCAT master initialized");

        // 슬레이브 검색 및 설정
        if (!master.ConfigureSlaves())
        {
            Console.WriteLine("No slaves found or configuration failed");
            return;
        }

        Console.WriteLine($"Found {master.SlaveCount} slave(s)");
        Console.WriteLine($"Expected WKC: {master.ExpectedWKC}");

        // 슬레이브 정보 출력
        foreach (var slave in master.Slaves)
        {
            Console.WriteLine($"\n{slave}");
            Console.WriteLine($"  State: {slave.State}");
            Console.WriteLine($"  Outputs: {slave.OutputBytes} bytes");
            Console.WriteLine($"  Inputs: {slave.InputBytes} bytes");
        }

        // OPERATIONAL 상태로 전환
        Console.WriteLine("\nSwitching to OPERATIONAL state...");
        if (!master.SetOperational())
        {
            Console.WriteLine("Failed to reach OPERATIONAL state");
            return;
        }

        Console.WriteLine("Operational state reached!");

        // 수동 프로세스 데이터 교환 (10회)
        Console.WriteLine("\nExchanging process data...");
        for (int i = 0; i < 10; i++)
        {
            int wkc = master.ExchangeProcessData();
            Console.WriteLine($"Cycle {i + 1}: WKC = {wkc}");

            // 첫 번째 슬레이브의 입력 읽기
            if (master.Slaves.Count > 0)
            {
                var inputs = master.Slaves[0].ReadInputs();
                Console.WriteLine($"  Slave 1 inputs: {BitConverter.ToString(inputs)}");
            }

            System.Threading.Thread.Sleep(10);
        }

        // INIT 상태로 복귀
        Console.WriteLine("\nReturning to INIT state...");
        master.SetInit();

        Console.WriteLine("Done!");
    }
}
```

### 2. 순환 통신 예제

```csharp
using System;
using System.Threading;
using EtherCATMaster.Wrappers;

class CyclicExample
{
    static void Main(string[] args)
    {
        using var master = new EtherCATMaster();

        // 이벤트 핸들러 등록
        master.StateChanged += (s, e) =>
        {
            Console.WriteLine($"State changed to: {e.NewState}");
        };

        master.WkcError += (s, e) =>
        {
            Console.WriteLine($"WKC Error! Expected: {e.Expected}, Actual: {e.Actual}");
        };

        // 초기화
        if (!master.Initialize("\\\\.\\NPF_{YOUR-ADAPTER-GUID}"))
        {
            Console.WriteLine("Initialization failed");
            return;
        }

        // 슬레이브 설정
        if (!master.ConfigureSlaves())
        {
            Console.WriteLine("Slave configuration failed");
            return;
        }

        // OPERATIONAL 상태로 전환
        if (!master.SetOperational())
        {
            Console.WriteLine("Failed to reach OPERATIONAL");
            return;
        }

        // 사이클 시간 설정 (1ms)
        master.CycleTime = 1000;

        // 순환 통신 시작
        Console.WriteLine("Starting cyclic communication (Press any key to stop)...");
        master.StartCyclicCommunication();

        // 애플리케이션 로직
        while (!Console.KeyAvailable)
        {
            // 슬레이브 데이터 처리
            if (master.Slaves.Count > 0)
            {
                var slave = master.Slaves[0];

                // 입력 읽기
                var inputs = slave.ReadInputs();

                // 출력 쓰기 (예: LED 토글)
                byte[] outputs = new byte[slave.OutputBytes];
                outputs[0] = (byte)((DateTime.Now.Second % 2) * 0xFF);
                slave.WriteOutputs(outputs);
            }

            Thread.Sleep(100);
        }

        // 순환 통신 중지
        Console.WriteLine("Stopping cyclic communication...");
        master.StopCyclicCommunication();

        Console.WriteLine("Exiting...");
    }
}
```

### 3. CoE SDO 읽기/쓰기 예제

```csharp
using System;
using EtherCATMaster.Wrappers;

class CoEExample
{
    static void Main(string[] args)
    {
        using var master = new EtherCATMaster();

        // 초기화 및 설정
        if (!master.Initialize("\\\\.\\NPF_{YOUR-ADAPTER-GUID}") ||
            !master.ConfigureSlaves())
        {
            Console.WriteLine("Initialization failed");
            return;
        }

        if (master.Slaves.Count == 0)
        {
            Console.WriteLine("No slaves found");
            return;
        }

        var slave = master.Slaves[0];

        // PRE-OP 상태에서 SDO 접근 가능
        Console.WriteLine("Reading SDO parameters...");

        try
        {
            // 예: 0x1000:00 (Device Type) 읽기
            uint deviceType = slave.ReadSDO<uint>(0x1000, 0);
            Console.WriteLine($"Device Type: 0x{deviceType:X}");

            // 예: 0x1008:00 (Device Name) 읽기
            // 문자열은 별도 처리 필요

            // 예: 0x6040:00 (Controlword) 쓰기
            ushort controlword = 0x0006;  // Shutdown
            slave.WriteSDO<ushort>(0x6040, 0, controlword);
            Console.WriteLine($"Controlword written: 0x{controlword:X}");

            // 예: 0x6041:00 (Statusword) 읽기
            ushort statusword = slave.ReadSDO<ushort>(0x6041, 0);
            Console.WriteLine($"Statusword: 0x{statusword:X}");
        }
        catch (Exception ex)
        {
            Console.WriteLine($"SDO error: {ex.Message}");
        }

        Console.WriteLine("Done!");
    }
}
```

### 4. WPF 애플리케이션 예제

```csharp
// MainWindow.xaml.cs
using System;
using System.Windows;
using System.Windows.Threading;
using EtherCATMaster.Wrappers;

namespace EtherCATWpfApp
{
    public partial class MainWindow : Window
    {
        private EtherCATMaster? _master;
        private DispatcherTimer _updateTimer;

        public MainWindow()
        {
            InitializeComponent();

            _updateTimer = new DispatcherTimer();
            _updateTimer.Interval = TimeSpan.FromMilliseconds(100);
            _updateTimer.Tick += UpdateTimer_Tick;
        }

        private void ConnectButton_Click(object sender, RoutedEventArgs e)
        {
            try
            {
                _master = new EtherCATMaster();

                if (!_master.Initialize("\\\\.\\NPF_{YOUR-ADAPTER-GUID}"))
                {
                    MessageBox.Show("Failed to initialize");
                    return;
                }

                if (!_master.ConfigureSlaves())
                {
                    MessageBox.Show("No slaves found");
                    return;
                }

                if (!_master.SetOperational())
                {
                    MessageBox.Show("Failed to reach OPERATIONAL");
                    return;
                }

                _master.StartCyclicCommunication();
                _updateTimer.Start();

                StatusTextBlock.Text = "Connected";
                SlaveCountTextBlock.Text = _master.SlaveCount.ToString();
            }
            catch (Exception ex)
            {
                MessageBox.Show($"Error: {ex.Message}");
            }
        }

        private void DisconnectButton_Click(object sender, RoutedEventArgs e)
        {
            _updateTimer.Stop();
            _master?.StopCyclicCommunication();
            _master?.Dispose();
            _master = null;

            StatusTextBlock.Text = "Disconnected";
        }

        private void UpdateTimer_Tick(object? sender, EventArgs e)
        {
            if (_master == null || !_master.IsOperational)
                return;

            // UI 업데이트
            WkcTextBlock.Text = $"{_master.CurrentWKC} / {_master.ExpectedWKC}";

            // 슬레이브 데이터 표시
            if (_master.Slaves.Count > 0)
            {
                var slave = _master.Slaves[0];
                var inputs = slave.ReadInputs();
                InputDataTextBlock.Text = BitConverter.ToString(inputs);
            }
        }

        protected override void OnClosed(EventArgs e)
        {
            _master?.Dispose();
            base.OnClosed(e);
        }
    }
}
```

---

## 고급 기능

### 1. 비동기 SDO 읽기/쓰기

```csharp
using System.Threading.Tasks;

public class EtherCATSlaveAsync
{
    private readonly EtherCATSlave _slave;

    public EtherCATSlaveAsync(EtherCATSlave slave)
    {
        _slave = slave;
    }

    public Task<T> ReadSDOAsync<T>(ushort index, byte subindex) where T : struct
    {
        return Task.Run(() => _slave.ReadSDO<T>(index, subindex));
    }

    public Task WriteSDOAsync<T>(ushort index, byte subindex, T value) where T : struct
    {
        return Task.Run(() => _slave.WriteSDO(index, subindex, value));
    }
}

// 사용 예
var slaveAsync = new EtherCATSlaveAsync(master.Slaves[0]);
uint deviceType = await slaveAsync.ReadSDOAsync<uint>(0x1000, 0);
```

### 2. 타입 안전 PDO 매핑

```csharp
using System.Runtime.InteropServices;

[StructLayout(LayoutKind.Sequential, Pack = 1)]
public struct DriveOutputPDO
{
    public ushort Controlword;
    public int TargetPosition;
    public int TargetVelocity;
}

[StructLayout(LayoutKind.Sequential, Pack = 1)]
public struct DriveInputPDO
{
    public ushort Statusword;
    public int ActualPosition;
    public int ActualVelocity;
}

public class TypedPDOAccess
{
    private readonly EtherCATSlave _slave;

    public TypedPDOAccess(EtherCATSlave slave)
    {
        _slave = slave;
    }

    public DriveInputPDO ReadInputs()
    {
        var data = _slave.ReadInputs();
        GCHandle handle = GCHandle.Alloc(data, GCHandleType.Pinned);
        try
        {
            return Marshal.PtrToStructure<DriveInputPDO>(handle.AddrOfPinnedObject());
        }
        finally
        {
            handle.Free();
        }
    }

    public void WriteOutputs(DriveOutputPDO outputs)
    {
        int size = Marshal.SizeOf<DriveOutputPDO>();
        byte[] data = new byte[size];
        IntPtr ptr = Marshal.AllocHGlobal(size);
        try
        {
            Marshal.StructureToPtr(outputs, ptr, false);
            Marshal.Copy(ptr, data, 0, size);
            _slave.WriteOutputs(data);
        }
        finally
        {
            Marshal.FreeHGlobal(ptr);
        }
    }
}

// 사용
var pdoAccess = new TypedPDOAccess(master.Slaves[0]);

var outputs = new DriveOutputPDO
{
    Controlword = 0x000F,
    TargetPosition = 1000,
    TargetVelocity = 500
};
pdoAccess.WriteOutputs(outputs);

var inputs = pdoAccess.ReadInputs();
Console.WriteLine($"Position: {inputs.ActualPosition}");
```

### 3. 슬레이브 상태 머신

```csharp
public class SlaveStateMachine
{
    private readonly EtherCATSlave _slave;

    public SlaveStateMachine(EtherCATSlave slave)
    {
        _slave = slave;
    }

    public bool EnableDrive()
    {
        // CIA 402 상태 머신
        try
        {
            // 1. Shutdown
            _slave.WriteSDO<ushort>(0x6040, 0, 0x0006);
            Thread.Sleep(100);

            // 2. Switch On
            _slave.WriteSDO<ushort>(0x6040, 0, 0x0007);
            Thread.Sleep(100);

            // 3. Enable Operation
            _slave.WriteSDO<ushort>(0x6040, 0, 0x000F);
            Thread.Sleep(100);

            // Statusword 확인
            ushort statusword = _slave.ReadSDO<ushort>(0x6041, 0);
            return (statusword & 0x6F) == 0x27;  // Operation Enabled
        }
        catch
        {
            return false;
        }
    }

    public void DisableDrive()
    {
        _slave.WriteSDO<ushort>(0x6040, 0, 0x0006);  // Shutdown
    }
}
```

---

## 디버깅 및 문제 해결

### 1. WinPcap/Npcap 문제

#### 증상: "ec_init failed" 오류

**해결**:
```csharp
// 관리자 권한 확인
var identity = System.Security.Principal.WindowsIdentity.GetCurrent();
var principal = new System.Security.Principal.WindowsPrincipal(identity);
bool isAdmin = principal.IsInRole(System.Security.Principal.WindowsBuiltInRole.Administrator);

if (!isAdmin)
{
    Console.WriteLine("WARNING: Not running as administrator!");
}

// Npcap 서비스 확인
var sc = new System.ServiceProcess.ServiceController("npcap");
if (sc.Status != System.ServiceProcess.ServiceControllerStatus.Running)
{
    Console.WriteLine("Npcap service is not running!");
}
```

### 2. DLL 로딩 실패

#### app.config 설정

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <runtime>
    <assemblyBinding xmlns="urn:schemas-microsoft-com:asm.v1">
      <probing privatePath="NativeLibraries\x64;NativeLibraries\x86" />
    </assemblyBinding>
  </runtime>
</configuration>
```

### 3. 메모리 누수 방지

```csharp
// GC 핸들 추적
public class SafeGCHandle : IDisposable
{
    private GCHandle _handle;

    public SafeGCHandle(object value, GCHandleType type)
    {
        _handle = GCHandle.Alloc(value, type);
    }

    public IntPtr AddrOfPinnedObject() => _handle.AddrOfPinnedObject();

    public void Dispose()
    {
        if (_handle.IsAllocated)
        {
            _handle.Free();
        }
    }
}
```

### 4. 로깅

```csharp
using Microsoft.Extensions.Logging;

public class LoggingEtherCATMaster : EtherCATMaster
{
    private readonly ILogger _logger;

    public LoggingEtherCATMaster(ILogger<LoggingEtherCATMaster> logger)
    {
        _logger = logger;
    }

    public new bool Initialize(string adapter)
    {
        _logger.LogInformation($"Initializing with adapter: {adapter}");
        bool result = base.Initialize(adapter);
        _logger.LogInformation($"Initialization result: {result}");
        return result;
    }
}
```

---

## 참고 자료

### 공식 문서
- **SOEM GitHub**: https://github.com/OpenEtherCATsociety/SOEM
- **SOEM 문서**: https://docs.rt-labs.com/soem
- **EtherCAT 기술 협회**: https://www.ethercat.org/
- **Npcap**: https://npcap.com/

### .NET 관련
- **P/Invoke 가이드**: https://learn.microsoft.com/en-us/dotnet/standard/native-interop/pinvoke
- **Marshaling**: https://learn.microsoft.com/en-us/dotnet/framework/interop/marshalling-data-with-platform-invoke

### 예제 프로젝트
- GitHub 검색: "SOEM C# wrapper"
- "EtherCAT .NET"

---

## 라이선스

SOEM은 이중 라이선스로 제공됩니다:
- **GPLv3**: 오픈소스 프로젝트
- **Commercial License**: 상용 제품

자세한 내용은 `LICENSE.md` 파일을 참조하세요.
