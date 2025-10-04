import React, { useState } from 'react';
import { CreditCard, Shield, Database, Zap, Globe, Lock, CheckCircle, AlertCircle, TrendingUp, Smartphone, } from 'lucide-react';

export default function PaymentGatewayArchitecture() {
  const [activeTab, setActiveTab] = useState('architecture');
  const [selectedComponent, setSelectedComponent] = useState(null);

  const components = {
    frontend: {
      title: "Frontend Layer",
      icon: <Smartphone className="w-6 h-6" />,
      color: "from-blue-500 to-blue-600",
      items: [
        { name: "Payment Widget SDK", desc: "Embeddable JS/React component for merchants", tech: "React, Vue, Vanilla JS" },
        { name: "Hosted Checkout Page", desc: "PCI-compliant hosted payment page", tech: "Next.js, TailwindCSS" },
        { name: "Mobile SDKs", desc: "iOS (Swift) & Android (Kotlin) SDKs", tech: "Native + React Native wrapper" },
        { name: "Admin Dashboard", desc: "Merchant portal for analytics & settings", tech: "React + Recharts" },
        { name: "Tokenization UI", desc: "Secure card input with real-time validation", tech: "Stripe Elements-like" }
      ]
    },
    api: {
      title: "API Gateway & Services",
      icon: <Server className="w-6 h-6" />,
      color: "from-green-500 to-green-600",
      items: [
        { name: "API Gateway", desc: "Rate limiting, auth, routing", tech: "Kong / AWS API Gateway" },
        { name: "Payment Processing Service", desc: "Core payment logic & orchestration", tech: "Node.js / Go" },
        { name: "Tokenization Service", desc: "PCI-compliant card tokenization", tech: "Isolated microservice" },
        { name: "Payment Method Service", desc: "Cards, wallets, crypto, bank transfers", tech: "Plugin architecture" },
        { name: "Subscription Service", desc: "Recurring billing & dunning", tech: "Node.js + Bull queue" },
        { name: "Refund & Dispute Service", desc: "Chargeback handling", tech: "Event-driven" },
        { name: "Fraud Detection Engine", desc: "ML-based risk scoring", tech: "Python + TensorFlow" },
        { name: "Webhook Service", desc: "Event notifications to merchants", tech: "Reliable delivery with retries" }
      ]
    },
    processors: {
      title: "Payment Processor Integration",
      icon: <CreditCard className="w-6 h-6" />,
      color: "from-purple-500 to-purple-600",
      items: [
        { name: "Stripe Connector", desc: "Card payments, Apple/Google Pay", tech: "Stripe API" },
        { name: "PayPal Connector", desc: "PayPal, Venmo integration", tech: "PayPal SDK" },
        { name: "Crypto Gateway", desc: "Bitcoin, Ethereum, USDT payments", tech: "Web3, Coinbase Commerce" },
        { name: "Bank Transfer (ACH/SEPA)", desc: "Direct bank payments", tech: "Plaid, Wise API" },
        { name: "Local Payment Methods", desc: "Regional options (Alipay, UPI, etc.)", tech: "Multi-provider" },
        { name: "Smart Routing", desc: "Optimize by cost, success rate, region", tech: "ML-based routing" }
      ]
    },
    data: {
      title: "Data & Storage Layer",
      icon: <Database className="w-6 h-6" />,
      color: "from-orange-500 to-orange-600",
      items: [
        { name: "Primary Database", desc: "Transactions, users, merchants", tech: "PostgreSQL (ACID)" },
        { name: "Vault Database", desc: "Encrypted sensitive data (PCI DSS)", tech: "Separate encrypted PostgreSQL" },
        { name: "Cache Layer", desc: "Session, rate limits, hot data", tech: "Redis Cluster" },
        { name: "Analytics DB", desc: "Business intelligence & reporting", tech: "ClickHouse / BigQuery" },
        { name: "Event Store", desc: "Audit trail, event sourcing", tech: "Kafka / EventStoreDB" },
        { name: "Object Storage", desc: "Receipts, invoices, documents", tech: "S3 / GCS" }
      ]
    },
    security: {
      title: "Security & Compliance",
      icon: <Shield className="w-6 h-6" />,
      color: "from-red-500 to-red-600",
      items: [
        { name: "PCI DSS Level 1", desc: "Full compliance for card data", tech: "Tokenization, no raw card storage" },
        { name: "Encryption", desc: "End-to-end encryption", tech: "TLS 1.3, AES-256" },
        { name: "Key Management", desc: "Secure key rotation", tech: "AWS KMS / HashiCorp Vault" },
        { name: "3D Secure 2.0", desc: "Strong customer authentication", tech: "3DS integration" },
        { name: "Anti-Fraud System", desc: "Real-time risk analysis", tech: "ML models, velocity checks" },
        { name: "Access Control", desc: "RBAC, API key management", tech: "OAuth 2.0, JWT" },
        { name: "Audit Logging", desc: "Immutable audit trail", tech: "Write-once logs" }
      ]
    },
    infrastructure: {
      title: "Infrastructure & DevOps",
      icon: <Cloud className="w-6 h-6" />,
      color: "from-gray-600 to-gray-700",
      items: [
        { name: "Multi-Cloud Setup", desc: "High availability across regions", tech: "AWS + GCP" },
        { name: "Kubernetes", desc: "Container orchestration", tech: "EKS / GKE" },
        { name: "Load Balancers", desc: "Global traffic distribution", tech: "AWS ALB, CloudFlare" },
        { name: "CI/CD Pipeline", desc: "Automated testing & deployment", tech: "GitHub Actions, ArgoCD" },
        { name: "Monitoring", desc: "Real-time system health", tech: "Prometheus, Grafana, Datadog" },
        { name: "Disaster Recovery", desc: "Multi-region failover", tech: "RTO < 15 min" }
      ]
    }
  };

  const integrationSteps = [
    { step: "1. Merchant Onboarding", desc: "KYC verification, account setup, API keys generation" },
    { step: "2. SDK Integration", desc: "Add payment widget to website/app with 5 lines of code" },
    { step: "3. Webhook Setup", desc: "Configure endpoints for payment events" },
    { step: "4. Test Mode", desc: "Full sandbox environment with test cards" },
    { step: "5. Go Live", desc: "Production approval after compliance check" }
  ];

  const miningAppIntegration = [
    { feature: "Buy Token Packages", flow: "User → Payment Gateway → Stripe/Crypto → Wallet credited" },
    { feature: "Premium Subscriptions", flow: "Monthly billing → Auto-renewal → Enhanced mining rates" },
    { feature: "In-App Purchases", flow: "Boosters, skins → One-time payment → Instant delivery" },
    { feature: "Withdraw Earnings", flow: "Token → Fiat conversion → Bank transfer/PayPal" },
    { feature: "P2P Marketplace", flow: "User-to-user trades → Escrow → Settlement" }
  ];

  return (
    <div className="min-h-screen bg-gradient-to-br from-slate-900 via-slate-800 to-slate-900 text-white p-6">
      <div className="max-w-7xl mx-auto">
        {/* Header */}
        <div className="text-center mb-8">
          <div className="flex items-center justify-center gap-3 mb-3">
            <CreditCard className="w-12 h-12 text-emerald-400" />
            <h1 className="text-4xl font-bold">Advanced Payment Gateway</h1>
          </div>
          <p className="text-slate-300 text-lg">Enterprise-Grade Payment Processing Platform</p>
          <div className="flex justify-center gap-4 mt-4 text-sm">
            <span className="px-3 py-1 bg-green-600 rounded-full">PCI DSS Compliant</span>
            <span className="px-3 py-1 bg-blue-600 rounded-full">Multi-Currency</span>
            <span className="px-3 py-1 bg-purple-600 rounded-full">Crypto Support</span>
          </div>
        </div>

        {/* Tabs */}
        <div className="flex gap-2 mb-6 overflow-x-auto">
          {['architecture', 'integration', 'mining-app'].map(tab => (
            <button
              key={tab}
              onClick={() => setActiveTab(tab)}
              className={`px-6 py-3 rounded-lg font-semibold whitespace-nowrap transition-all ${
                activeTab === tab 
                  ? 'bg-emerald-600 text-white' 
                  : 'bg-slate-700 text-slate-300 hover:bg-slate-600'
              }`}
            >
              {tab === 'architecture' && 'System Architecture'}
              {tab === 'integration' && 'Merchant Integration'}
              {tab === 'mining-app' && 'Mining App Integration'}
            </button>
          ))}
        </div>

        {/* Architecture Tab */}
        {activeTab === 'architecture' && (
          <div className="space-y-4">
            <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
              {Object.entries(components).map(([key, comp]) => (
                <div
                  key={key}
                  onClick={() => setSelectedComponent(selectedComponent === key ? null : key)}
                  className={`bg-gradient-to-br ${comp.color} rounded-xl p-5 cursor-pointer 
                    transition-all hover:scale-105 hover:shadow-2xl ${
                    selectedComponent === key ? 'ring-4 ring-white' : ''
                  }`}
                >
                  <div className="flex items-center gap-3 mb-2">
                    {comp.icon}
                    <h3 className="font-bold text-lg">{comp.title}</h3>
                  </div>
                  <p className="text-sm opacity-90">{comp.items.length} components</p>
                </div>
              ))}
            </div>

            {selectedComponent && (
              <div className="bg-slate-800 rounded-xl p-6 border border-slate-700">
                <h2 className="text-2xl font-bold mb-4 text-emerald-400 flex items-center gap-2">
                  {components[selectedComponent].icon}
                  {components[selectedComponent].title}
                </h2>
                <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
                  {components[selectedComponent].items.map((item, idx) => (
                    <div key={idx} className="bg-slate-700 rounded-lg p-4 hover:bg-slate-650 transition-colors">
                      <h4 className="font-semibold text-emerald-300 mb-2">{item.name}</h4>
                      <p className="text-sm text-slate-300 mb-2">{item.desc}</p>
                      <p className="text-xs text-slate-400 font-mono">{item.tech}</p>
                    </div>
                  ))}
                </div>
              </div>
            )}

            <div className="grid md:grid-cols-2 gap-6 mt-8">
              <div className="bg-slate-800 rounded-xl p-6 border border-emerald-600">
                <h3 className="text-xl font-bold mb-4 flex items-center gap-2 text-emerald-400">
                  <Zap className="w-5 h-5" />
                  Key Features
                </h3>
                <ul className="space-y-2 text-slate-300">
                  <li className="flex items-start gap-2">
                    <CheckCircle className="w-5 h-5 text-green-400 mt-0.5 flex-shrink-0" />
                    <span>Support 150+ currencies & 40+ payment methods</span>
                  </li>
                  <li className="flex items-start gap-2">
                    <CheckCircle className="w-5 h-5 text-green-400 mt-0.5 flex-shrink-0" />
                    <span>Smart routing optimizes success rates & costs</span>
                  </li>
                  <li className="flex items-start gap-2">
                    <CheckCircle className="w-5 h-5 text-green-400 mt-0.5 flex-shrink-0" />
                    <span>Real-time fraud detection (ML-powered)</span>
                  </li>
                  <li className="flex items-start gap-2">
                    <CheckCircle className="w-5 h-5 text-green-400 mt-0.5 flex-shrink-0" />
                    <span>Instant payouts to merchants (T+0 settlement)</span>
                  </li>
                  <li className="flex items-start gap-2">
                    <CheckCircle className="w-5 h-5 text-green-400 mt-0.5 flex-shrink-0" />
                    <span>99.99% uptime SLA with multi-region failover</span>
                  </li>
                  <li className="flex items-start gap-2">
                    <CheckCircle className="w-5 h-5 text-green-400 mt-0.5 flex-shrink-0" />
                    <span>White-label solution for enterprises</span>
                  </li>
                </ul>
              </div>

              <div className="bg-slate-800 rounded-xl p-6 border border-red-600">
                <h3 className="text-xl font-bold mb-4 flex items-center gap-2 text-red-400">
                  <Shield className="w-5 h-5" />
                  Security First
                </h3>
                <ul className="space-y-2 text-slate-300">
                  <li className="flex items-start gap-2">
                    <Lock className="w-5 h-5 text-red-400 mt-0.5 flex-shrink-0" />
                    <span>PCI DSS Level 1 certified infrastructure</span>
                  </li>
                  <li className="flex items-start gap-2">
                    <Lock className="w-5 h-5 text-red-400 mt-0.5 flex-shrink-0" />
                    <span>No raw card data ever touches your servers</span>
                  </li>
                  <li className="flex items-start gap-2">
                    <Lock className="w-5 h-5 text-red-400 mt-0.5 flex-shrink-0" />
                    <span>End-to-end encryption (TLS 1.3 + AES-256)</span>
                  </li>
                  <li className="flex items-start gap-2">
                    <Lock className="w-5 h-5 text-red-400 mt-0.5 flex-shrink-0" />
                    <span>3D Secure 2.0 for strong authentication</span>
                  </li>
                  <li className="flex items-start gap-2">
                    <Lock className="w-5 h-5 text-red-400 mt-0.5 flex-shrink-0" />
                    <span>SOC 2 Type II & GDPR compliant</span>
                  </li>
                  <li className="flex items-start gap-2">
                    <Lock className="w-5 h-5 text-red-400 mt-0.5 flex-shrink-0" />
                    <span>24/7 fraud monitoring & alerts</span>
                  </li>
                </ul>
              </div>
            </div>
          </div>
        )}

        {/* Integration Tab */}
        {activeTab === 'integration' && (
          <div className="space-y-6">
            <div className="bg-slate-800 rounded-xl p-6 border border-slate-700">
              <h2 className="text-2xl font-bold mb-6 text-emerald-400">How Merchants Integrate</h2>
              <div className="space-y-4">
                {integrationSteps.map((item, idx) => (
                  <div key={idx} className="flex items-start gap-4 bg-slate-700 rounded-lg p-4">
                    <div className="w-10 h-10 rounded-full bg-emerald-600 flex items-center justify-center font-bold flex-shrink-0">
                      {idx + 1}
                    </div>
                    <div>
                      <h3 className="font-semibold text-lg mb-1">{item.step}</h3>
                      <p className="text-slate-300">{item.desc}</p>
                    </div>
                  </div>
                ))}
              </div>
            </div>

            <div className="grid md:grid-cols-2 gap-6">
              <div className="bg-slate-800 rounded-xl p-6 border border-blue-600">
                <h3 className="text-xl font-bold mb-4 text-blue-400">Simple Integration Code</h3>
                <div className="bg-slate-900 rounded-lg p-4 font-mono text-sm">
                  <pre className="text-green-400 overflow-x-auto">{`<script src="gateway.js"></script>
<script>
  const gateway = Gateway({
    apiKey: 'pk_live_xxx'
  });
  
  gateway.createPayment({
    amount: 4999,
    currency: 'USD',
    onSuccess: (payment) => {
      // Handle success
    }
  });
</script>`}</pre>
                </div>
              </div>

              <div className="bg-slate-800 rounded-xl p-6 border border-purple-600">
                <h3 className="text-xl font-bold mb-4 text-purple-400">Webhook Example</h3>
                <div className="bg-slate-900 rounded-lg p-4 font-mono text-sm">
                  <pre className="text-green-400 overflow-x-auto">{`{
  "event": "payment.success",
  "payment_id": "pay_abc123",
  "amount": 4999,
  "currency": "USD",
  "status": "completed",
  "timestamp": "2025-10-04T10:30:00Z"
}`}</pre>
                </div>
              </div>
            </div>
          </div>
        )}

        {/* Mining App Integration Tab */}
        {activeTab === 'mining-app' && (
          <div className="space-y-6">
            <div className="bg-gradient-to-r from-blue-900 to-purple-900 rounded-xl p-6 border border-blue-500">
              <h2 className="text-2xl font-bold mb-4 flex items-center gap-2">
                <Globe className="w-6 h-6" />
                Payment Gateway ↔ Mining App Integration
              </h2>
              <p className="text-slate-300">
                Seamlessly connect your payment gateway to the gamified mining app for complete monetization
              </p>
            </div>

            <div className="grid gap-4">
              {miningAppIntegration.map((item, idx) => (
                <div key={idx} className="bg-slate-800 rounded-xl p-5 border border-slate-700 hover:border-emerald-500 transition-colors">
                  <div className="flex items-center gap-3 mb-3">
                    <div className="w-8 h-8 rounded-full bg-emerald-600 flex items-center justify-center text-sm font-bold">
                      {idx + 1}
                    </div>
                    <h3 className="font-bold text-lg text-emerald-400">{item.feature}</h3>
                  </div>
                  <div className="ml-11">
                    <div className="bg-slate-700 rounded-lg p-3 font-mono text-sm text-slate-300">
                      {item.flow}
                    </div>
                  </div>
                </div>
              ))}
            </div>

            <div className="bg-slate-800 rounded-xl p-6 border border-yellow-600">
              <h3 className="text-xl font-bold mb-4 text-yellow-400 flex items-center gap-2">
                <TrendingUp className="w-6 h-6" />
                Revenue Streams for Mining App
              </h3>
              <div className="grid md:grid-cols-2 gap-4">
                <div className="bg-slate-700 rounded-lg p-4">
                  <h4 className="font-semibold text-emerald-300 mb-2">One-Time Purchases</h4>
                  <ul className="text-sm text-slate-300 space-y-1">
                    <li>• Token packages ($0.99 - $99.99)</li>
                    <li>• Mining boosters & power-ups</li>
                    <li>• Cosmetic items (skins, themes)</li>
                    <li>• Ad removal (one-time fee)</li>
                  </ul>
                </div>
                <div className="bg-slate-700 rounded-lg p-4">
                  <h4 className="font-semibold text-purple-300 mb-2">Subscriptions</h4>
                  <ul className="text-sm text-slate-300 space-y-1">
                    <li>• Premium tier ($4.99/month)</li>
                    <li>• VIP mining rates (2x-5x boost)</li>
                    <li>• Exclusive features & early access</li>
                    <li>• Auto-mining while offline</li>
                  </ul>
                </div>
                <div className="bg-slate-700 rounded-lg p-4">
                  <h4 className="font-semibold text-blue-300 mb-2">Crypto Payments</h4>
                  <ul className="text-sm text-slate-300 space-y-1">
                    <li>• Buy tokens with BTC/ETH/USDT</li>
                    <li>• Lower fees than credit cards</li>
                    <li>• Instant settlement</li>
                    <li>• Appeal to crypto-native users</li>
                  </ul>
                </div>
                <div className="bg-slate-700 rounded-lg p-4">
                  <h4 className="font-semibold text-orange-300 mb-2">Withdrawals</h4>
                  <ul className="text-sm text-slate-300 space-y-1">
                    <li>• Convert mined tokens to fiat</li>
                    <li>• PayPal, bank transfer, crypto</li>
                    <li>• Small fee per withdrawal (1-3%)</li>
                    <li>• Mini
