# Media Platform - Sistema Descentralizado de Gestión y Distribución de Contenido Multimedia

- **Autores**: Blanca Atienzar, Pere A. Prats y Carlos Segura 
- **Asignatura**: Gestió i Distribució de la Informació Empresarial (21753)  
- **Fecha**: 2026-05-28
- **URL**: https://gdie2607.ltim.uib.es/blockchain/

## 1. Descripción del Sistema

**Media Platform** es una aplicación descentralizada que implementa un sistema de gestión y distribución de contenido multimedia (vídeo y audio) utilizando tecnologías blockchain e infraestructuras distribuidas. El sistema permite a los usuarios registrar, almacenar y consultar contenido multimedia de forma segura, manteniendo control total sobre sus metadatos y permisos de acceso.

### Problema que resuelve

El almacenamiento centralizado de contenido multimedia presenta limitaciones en cuanto a escalabilidad, censura y control de datos. Media Platform propone una solución basada en tecnologías distribuidas donde:

- **El contenido multimedia** se almacena en IPFS (InterPlanetary File System), garantizando disponibilidad distribuida y resistencia a censura.
- **Los metadatos y permisos** se gestionan mediante un smart contract en Ethereum, proporcionando un registro inmutable y verificable.
- **La identificación del usuario** se realiza a través de wallets Ethereum (MetaMask), eliminando la necesidad de servidores centralizados de autenticación.

---

## 2. Arquitectura y Componentes

### 2.1 Diagrama de Arquitectura

```
┌─────────────────────────────────────────────────────────────────┐
│                     NAVEGADOR DEL USUARIO                       │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │           FRONTEND (React + Semantic UI)                │   │
│  │  ┌─────────────────────────────────────────────────┐   │   │
│  │  │  • App.js: componente principal                  │   │   │
│  │  │  • IpfsUpload.js: gestor de cargas              │   │   │
│  │  │  • getContract.js: conexión MetaMask            │   │   │
│  │  └─────────────────────────────────────────────────┘   │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
           │                          │                    │
           │ Subida archivos          │ Transacciones      │ Eventos
           ▼                          ▼                    ▼
┌─────────────────────────────────────────────────────────────────┐
│                     RED BLOCKCHAIN (Ethereum)                   │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │        Smart Contract: MediaPlatform (Solidity)         │   │
│  │  • Registro de CIDs de IPFS                            │   │
│  │  • Gestión de metadatos                                │   │
│  │  • Control de permisos de acceso                       │   │
│  │  • Emisión de eventos                                  │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
           │
           │ CID + Metadatos
           ▼
┌─────────────────────────────────────────────────────────────────┐
│                    IPFS (Sistema Distribuido)                   │
│  • Almacenamiento del contenido multimedia                      │
│  • Gateway Pinata para acceso HTTP                              │
│  • Persistencia mediante pinning                                │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 Componentes Principales

#### **2.2.1 Frontend (React)**
- **Ubicación**: `/frontend`
- **Tecnologías**: React 18, Semantic UI React, ethers.js v6
- **Responsabilidades**:
  - Interfaz de usuario para conectar MetaMask
  - Formulario de carga de contenido multimedia
  - Selección y validación de archivos (vídeo/audio)
  - Comunicación con el smart contract
  - Gestión del estado de aplicación

**Archivos clave**:
- `App.js`: componente raíz que gestiona la conexión con MetaMask y el flujo principal
- `IpfsUpload.js`: componente especializado en cargas de archivos a IPFS mediante Pinata
- `getContract.js`: utilidades para conectar con MetaMask y obtener instancias del contrato

#### **2.2.2 Smart Contract (Solidity)**
- **Ubicación**: `/contracts/MediaPlatform.sol`
- **Lenguaje**: Solidity ^0.8.19
- **Responsabilidades**:
  - Registro descentralizado de contenido multimedia
  - Almacenamiento de metadatos en blockchain
  - Gestión de permisos de acceso
  - Auditoría inmutable mediante eventos

**Estructura de datos principal (struct Media)**:
```solidity
struct Media {
    uint256 id;              // Identificador único
    string cid;              // CID de IPFS del archivo
    string title;            // Título del contenido
    string author;           // Autor del contenido
    string description;      // Descripción
    string category;         // Categoría/etiqueta
    string thumbnailCid;     // CID de miniatura (opcional)
    string mediaType;        // Tipo: "video" o "audio"
    address owner;           // Dirección del propietario
    bool isPublic;           // Visibilidad pública/privada
}
```

#### **2.2.3 IPFS (InterPlanetary File System)**
- **Proveedor**: Pinata (servicio gestionado de IPFS)
- **Responsabilidades**:
  - Almacenamiento distribuido de archivos multimedia
  - Generación de Content Identifier (CID)
  - Pinning persistente del contenido
  - Acceso mediante gateway HTTP

---

## 3. Stack Tecnológico

### Backend/Smart Contracts
- **Solidity 0.8.19**: Lenguaje para escribir el smart contract
- **Hardhat**: Framework de desarrollo Ethereum local
- **ethers.js v6**: Biblioteca para interacción con blockchain
- **TypeChain**: Generación de tipos TypeScript para el contrato

### Frontend
- **React 18**: Framework UI
- **Semantic UI React**: Componentes visuales prediseñados
- **ethers.js v6**: Conexión con MetaMask y transacciones
- **Pinata API**: Subida de archivos a IPFS

### Infrastructure
- **Ethereum (Sepolia)**: Testnet para despliegue
- **IPFS/Pinata**: Almacenamiento distribuido
- **MetaMask**: Wallet y autenticación

---

## 4. Requisitos Previos

- [Node.js](https://nodejs.org/) (v18 o posterior)
- [npm](https://www.npmjs.com/) o [yarn](https://yarnpkg.com/)
- [MetaMask](https://metamask.io/) (extensión del navegador)
- Cuenta en [Pinata](https://pinata.cloud/) (para acceso a IPFS)
- Ethereum testnet ETH en Sepolia (obtener de [faucet](https://sepoliafaucet.com/))

---

## 5. Instrucciones de Ejecución

### 5.1 Instalación de Dependencias

```shell
# Instalar dependencias del proyecto principal
npm install

# Instalar dependencias del frontend React
npm run frontend:install
```

### 5.2 Compilación del Smart Contract

```shell
npm run compile
```

Esto compila los contratos Solidity en `/contracts` y genera los artefactos en `/artifacts`.

### 5.3 Pruebas

```shell
# Ejecutar tests
npm run test

# Ejecutar tests con reporte de gas
REPORT_GAS=true npm run test
```

### 5.4 Configuración del Entorno

Crear archivo `.env` en la raíz del proyecto:

```env
SEPOLIA_RPC_URL=https://rpc.sepolia.org
PRIVATE_KEY=0x... (nunca usar wallets con fondos reales)
```

Crear archivo `frontend/.env`:

```env
REACT_APP_PINATA_JWT=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

### 5.5 Desarrollo Local

#### Opción A: Desarrollo con Hardhat local

```shell
# Terminal 1: Iniciar nodo Hardhat
npm run node

# Terminal 2: Desplegar contratos en red local
npm run deploy:local

# Terminal 2: Copiar ABI al frontend
npm run copy-abi

# Terminal 3: Iniciar frontend
npm run frontend:start
```

Configurar MetaMask:
- Red personalizada: `http://127.0.0.1:8545`, Chain ID `31337`
- Importar cuenta de test de Hardhat usando su clave privada

#### Opción B: Despliegue en Sepolia

```shell
npm run deploy:sepolia
```

Actualizar `CONTRACT_ADDRESS` en `frontend/src/getContract.js` con la dirección desplegada.

---

## 6. Documentación Técnica

### 6.1 Smart Contract - Funciones Principales

#### `addMedia(string cid, string title, string author, bool isPublic) → uint256`
Registra contenido con metadatos mínimos.
- **Parámetros**:
  - `cid`: Identificador de IPFS del archivo
  - `title`: Título del contenido
  - `author`: Autor del contenido
  - `isPublic`: Visibilidad pública (true) o privada (false)
- **Retorno**: ID asignado al contenido

#### `addMediaWithMetadata(...) → uint256`
Registra contenido con metadatos ampliados (descripción, categoría, miniatura, tipo).
- Permite información más completa para el frontend

#### `grantAccess(uint256 id, address user)`
Concede permiso de acceso a un usuario específico.
- Solo puede ejecutarla el propietario del contenido
- Emite evento `AccessGranted`

#### `revokeAccess(uint256 id, address user)`
Revoca permiso de acceso a un usuario.
- Solo puede ejecutarla el propietario
- Emite evento `AccessRevoked`

#### `getMediaDetails(uint256 id) → Media`
Recupera todos los detalles del contenido si el usuario tiene acceso.
- Valida permisos antes de retornar datos

#### `getMediaSummary(uint256 id) → (title, author, owner, isPublic)`
Retorna información básica sin exponer el CID.
- Útil para listados públicos

### 6.2 Flujo de IPFS

**Proceso de carga:**

1. Usuario selecciona archivo (vídeo o audio) en el frontend
2. Frontend valida extensión y tamaño del archivo
3. Frontend envía archivo a Pinata mediante API REST
4. Pinata devuelve CID (Content Identifier)
5. Frontend muestra CID al usuario
6. Usuario confirma datos adicionales (título, autor, etc.)
7. Frontend ejecuta `addMediaWithMetadata()` en el smart contract
8. Smart contract registra el CID y metadatos en blockchain
9. Contenido ahora es accesible mediante `https://gateway.pinata.cloud/ipfs/{CID}`

**Ventajas de esta arquitectura:**
- Contenido multimedia no saturar blockchain (coste prohibitivo)
- Metadatos e información de propiedad en blockchain (inmutable)
- Contenido distribuido en IPFS (resistencia a censura)
- Gateway público accesible desde navegadores

### 6.3 Sistema de Permisos

**Modelo de control de acceso:**

- **Contenido público** (`isPublic = true`): Cualquier usuario puede verlo
- **Contenido privado** (`isPublic = false`): Solo el propietario por defecto
- **Permisos explícitos**: El propietario puede conceder acceso a direcciones específicas

**Verificación en el contrato:**
```solidity
function hasAccess(uint256 _id, address _user) internal view returns (bool) {
    if (mediaCatalog[_id].isPublic) return true;
    if (mediaCatalog[_id].owner == _user) return true;
    return mediaAccess[_id][_user];
}
```

---

## 7. Justificación de Decisiones Técnicas

### 7.1 ¿Por qué IPFS y no almacenamiento centralizado?

**Decisión**: Usar IPFS para contenido multimedia

**Justificación**:
- **Descentralización**: El contenido no depende de servidores centralizados
- **Resiliencia**: Múltiples nodos albergan copias del contenido
- **Resistencia a censura**: Imposible censurar contenido replicado globalmente
- **Integridad**: El CID es un hash del contenido; cualquier modificación cambia el CID
- **Eficiencia económica**: No saturar blockchain con datos grandes

**Limitaciones mitigadas**:
- Necesidad de Pinata para persistencia garantizada (nodo intermedio)
- Latencia de gateway comparable con CDN centralizado

### 7.2 ¿Por qué un smart contract para metadatos?

**Decisión**: Guardar CID y metadatos en blockchain, no solo en IPFS

**Justificación**:
- **Inmutabilidad**: Metadatos no pueden ser alterados después de registro
- **Auditoría**: Registro histórico completo de propietarship y cambios de permisos
- **Autoridad descentralizada**: No hay entidad central que valide metadatos
- **Queries indexadas**: Blockchain permite buscar por ID con garantía de unicidad

**Coste**:
- Gas por transacción (mitigado con batch processing si es necesario)
- Storage en blockchain limitado (mitigado usando solo metadatos, no archivos)

### 7.3 ¿Por qué MetaMask y no autenticación tradicional?

**Decisión**: Utilizar wallets Ethereum para identificación

**Justificación**:
- **No requiere servidor de autenticación**: La wallet es la prueba de identidad
- **Control de usuario**: El usuario controla su clave privada, no la plataforma
- **Estandarización**: Compatible con todo el ecosistema Ethereum
- **Transacciones autenticadas**: Las transacciones están criptográficamente firmadas

**Beneficios**:
- Eliminación de credenciales password (más seguro)
- Portabilidad: Misma wallet en múltiples DApps

### 7.4 ¿Por qué Hardhat para desarrollo local?

**Decisión**: Usar Hardhat en lugar de Ganache o Truffle

**Justificación**:
- **Entorno rápido**: Compilación y tests muy rápidos
- **Ignition framework**: Simplifica despliegues reproducibles
- **Red local integrada**: No necesaria configuración externa
- **Debugging mejorado**: Stack traces y errores más claros
- **TypeChain**: Tipos TypeScript para seguridad

---

## 8. Estructura del Proyecto

```
practica-gdie-beyond-the-door/
├── contracts/
│   └── MediaPlatform.sol          # Smart contract principal
├── ignition/
│   └── modules/
│       └── MediaPlatform.ts        # Script de despliegue
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── App.js                  # Componente principal
│   │   ├── IpfsUpload.js           # Gestor de cargas IPFS
│   │   ├── getContract.js          # Utilidades blockchain
│   │   ├── App.css
│   │   └── index.js
│   ├── package.json
│   └── .env                        # Config Pinata (git-ignored)
├── test/                           # Tests del smart contract
├── scripts/
│   └── copy-abi.js                 # Script auxiliar
├── hardhat.config.js               # Configuración Hardhat
├── package.json
├── .env                            # Config blockchain (git-ignored)
└── README.md
```

---

## 9. Funcionalidades Implementadas

### Nivel Mínimo (✓ Completado)

- [X] **Smart Contract**: Registro de CIDs de IPFS con metadatos
- [X] **Smart Contract**: Gestión de propietario mediante `msg.sender`
- [X] **Smart Contract**: Control de acceso básico (público/privado)
- [X] **IPFS**: Contenido multimedia alojado en IPFS/Pinata
- [X] **Frontend**: Formulario de carga de contenido multimedia
- [X] **Frontend**: Selección y validación de archivos
- [X] **Frontend**: Conexión con MetaMask
- [X] **Frontend**: Visualización de metadatos

---

## 10. Observaciones Finales

### 10.1 Claridad de la Arquitectura

La arquitectura implementa una **separación clara de responsabilidades**:

1. **Capa de datos**: IPFS para contenido, blockchain para metadatos
2. **Capa de lógica**: Smart contract gestiona reglas de negocio
3. **Capa de presentación**: React proporciona interfaz intuitiva

Esta separación permite que cada componente sea:
- **Independiente**: IPFS funciona sin blockchain, y viceversa
- **Escalable**: IPFS puede crecer sin afectar el smart contract
- **Auditable**: Cada transacción queda registrada en blockchain

### 10.2 Uso Correcto de Tecnologías Distribuidas

**IPFS como storage**:
- Aprovecha redundancia distribuida
- No sobrecarga blockchain
- Permite reproducción desde múltiples gateways

**Blockchain para registro**:
- Proporciona autoridad descentralizada
- Garantiza inmutabilidad de metadatos
- Auditoría transparente de cambios

**MetaMask como identidad**:
- Elimina servidores de autenticación
- Integración con ecosistema Ethereum
- Control total del usuario

### 10.3 Decisiones Técnicas Justificadas

Todas las decisiones (IPFS, Solidity, Hardhat, React) están basadas en:
- **Requisitos de la práctica**: Tecnologías distribuidas para información empresarial
- **Eficiencia económica**: Minimización de costes de gas
- **Escalabilidad**: Arquitectura que crece sin centralizarse
- **Seguridad**: Criptografía y control descentralizado
- **Usabilidad**: Interfaz intuitiva para usuarios no técnicos

### 10.4 Limitaciones Conocidas y Futuras Mejoras

**Limitaciones actuales**:
- Dependencia de Pinata para pinning persistente (punto de centralización parcial)
- No hay búsqueda/filtrado avanzado en frontend
- Tamaño máximo de archivo limitado por la API de Pinata
- Sin sistema de notificaciones en tiempo real

### 10.5 Cumplimiento de Requisitos de la Asignatura

[X] **Gestión de contenido multimedia**: Sistema completo de registro y distribución
[X] **Distribución de información**: IPFS + blockchain arquitectura
[X] **Servicios web y arquitecturas distribuidas**: Frontend React + blockchain
[X] **Blockchain para distribución**: Smart contract como autoridad descentralizada
[X] **Justificación técnica**: Cada componente tiene una razón bien definida

---

## 11. Recursos Adicionales

- [Documentación IPFS](https://docs.ipfs.io/)
- [Pinata API Reference](https://docs.pinata.cloud/)
- [Solidity Documentation](https://docs.soliditylang.org/)
- [ethers.js v6 Docs](https://docs.ethers.org/v6/)
- [Hardhat Documentation](https://hardhat.org/getting-started)
- [MetaMask Developer Docs](https://docs.metamask.io/)

---