@Library('deployment-library@main') _

// portofolio-event-music-be (ns portofolio) — PROD
// ESO: all env injected at runtime from Vault endless-creative-corps/portofolio-event-music-be.
// Exposed through ingress nginx-endlessapp at /server-api/portofolio-event-music-be/.
deployPipelineVaultEso(
    gitRepository: 'https://github.com/enrichoalkalas01/portofolio-event-music-be.git',
    gitBranch: 'master',
    gitCredentialsId: 'github-credentials',

    registryUrl: '192.168.20.21',
    registryCredentialsId: 'harbor-credentials',
    imageName: 'portofolio-event-music-be',
    imageFolder: 'other',

    namespace: 'portofolio',
    helmValuesFile: 'values/values.production.yml',
    servicePort: '30801',

    vaultRuntimePath: 'portofolio-event-music-be',
    vaultRuntimeStoreName: 'vault-backend-endless',
    vaultRuntimeRefreshInterval: '1m',
)
