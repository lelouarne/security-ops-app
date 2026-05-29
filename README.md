'use client'

import { useState, useRef } from 'react'
import SignatureCanvas from 'react-signature-canvas'
import {
  Shield,
  FileText,
  Download,
  Camera,
  CheckCircle2,
} from 'lucide-react'

export default function Home() {
  const [agent, setAgent] = useState('')
  const [password, setPassword] = useState('')
  const [isLoggedIn, setIsLoggedIn] = useState(false)
  const [email, setEmail] = useState('direction@entreprise.ch')
  const signatureAgentRef = useRef<any>(null)
  const signatureResponsableRef = useRef<any>(null)
  const [rapportEnvoye, setRapportEnvoye] = useState(false)
  const [photos, setPhotos] = useState<string[]>([])

  const login = () => {
    if (agent.trim() && password.trim()) {
      setIsLoggedIn(true)
    }
  }

  const envoyerRapport = () => {
    setRapportEnvoye(true)
  }

  const handlePhotoUpload = (
    e: React.ChangeEvent<HTMLInputElement>
  ) => {
    const files = e.target.files

    if (!files) return

    const imageUrls = Array.from(files).map((file) =>
      URL.createObjectURL(file)
    )

    setPhotos((prev) => [...prev, ...imageUrls])
  }

  if (!isLoggedIn) {
    return (
      <div className="min-h-screen flex items-center justify-center bg-gray-100 p-6">
        <div className="bg-white rounded-3xl shadow-xl p-8 w-full max-w-md">
          <div className="flex items-center gap-4 mb-8">
            <Shield className="w-10 h-10" />

            <div>
              <h1 className="text-2xl font-bold">
                SECURITY OPS
              </h1>

              <p className="text-gray-500 text-sm">
                Connexion sécurisée
              </p>
            </div>
          </div>

          <div className="space-y-4">
            <input
              type="text"
              placeholder="Identifiant agent"
              value={agent}
              onChange={(e) => setAgent(e.target.value)}
              className="w-full border rounded-2xl p-4"
            />

            <input
              type="password"
              placeholder="Mot de passe"
              value={password}
              onChange={(e) => setPassword(e.target.value)}
              className="w-full border rounded-2xl p-4"
            />

            <button
              onClick={login}
              className="w-full bg-black text-white rounded-2xl p-4 font-semibold"
            >
              Connexion
            </button>
          </div>
        </div>
      </div>
    )
  }

  return (
    <div className="min-h-screen bg-gray-100 flex">
      <aside className="w-80 bg-black text-white p-6">
        <h1 className="text-3xl font-bold">
          SECURITY OPS
        </h1>

        <p className="text-gray-400 mt-2">
          Gestion opérationnelle
        </p>
      </aside>

      <main className="flex-1 p-6 space-y-6">
        <section className="bg-black text-white rounded-3xl p-8 shadow-xl">
          <div className="flex items-center justify-between">
            <div>
              <h2 className="text-3xl font-bold">
                Journalière de service
              </h2>

              <p className="text-gray-400 mt-2">
                Rapport opérationnel sécurité
              </p>
            </div>

            <button className="border border-white px-5 py-3 rounded-2xl flex items-center gap-2">
              <Download className="w-5 h-5" />
              PDF
            </button>
          </div>
        </section>

        <section className="bg-white rounded-3xl shadow-lg p-6">
          <h2 className="text-2xl font-semibold mb-6">
            Heures de travail
          </h2>

          <div className="grid grid-cols-1 md:grid-cols-4 gap-4 mb-8">
            <input
              type="time"
              placeholder="Heure de début"
              className="border rounded-2xl p-4"
            />

            <input
              type="time"
              placeholder="Heure de fin"
              className="border rounded-2xl p-4"
            />

            <input
              type="number"
              placeholder="Temps de pause (min)"
              className="border rounded-2xl p-4"
            />

            <input
              type="number"
              placeholder="Total heures travaillées"
              className="border rounded-2xl p-4"
            />
          </div>
        </section>

        <section className="bg-white rounded-3xl shadow-lg p-6">
          <h2 className="text-2xl font-semibold mb-6">
            Informations générales
          </h2>

          <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
            <input
              type="text"
              placeholder="Nom de l'agent"
              className="border rounded-2xl p-4"
            />

            <input
              type="date"
              className="border rounded-2xl p-4"
            />
          </div>
        </section>

        <section className="bg-white rounded-3xl shadow-lg p-6">
          <h2 className="text-2xl font-semibold mb-6">
            Intervention
          </h2>

          <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
            <input
              type="text"
              placeholder="Nombre d'infractions"
              className="border rounded-2xl p-4"
            />

            <input
              type="text"
              placeholder="Nombre de palpations"
              className="border rounded-2xl p-4"
            />

            <input
              type="text"
              placeholder="Bien volé / objet concerné"
              className="border rounded-2xl p-4"
            />

            <input
              type="number"
              placeholder="Valeur estimée du bien (CHF)"
              className="border rounded-2xl p-4"
            />

            <input
              type="text"
              placeholder="Type de produit découvert"
              className="border rounded-2xl p-4"
            />

            <input
              type="text"
              placeholder="Décision prise suite à l'interpellation"
              className="border rounded-2xl p-4"
            />

            <textarea
              placeholder="Description complète de l'intervention"
              className="border rounded-2xl p-4 md:col-span-2 min-h-[160px]"
            />
          </div>
        </section>

        <section className="bg-white rounded-3xl shadow-lg p-6">
          <div className="flex items-center gap-3 mb-6">
            <Camera className="w-6 h-6" />

            <h2 className="text-2xl font-semibold">
              Preuves photographiques
            </h2>
          </div>

          <div className="space-y-6">
            <label className="flex items-center justify-center gap-3 bg-black text-white px-6 py-4 rounded-2xl cursor-pointer w-fit">
              <Camera className="w-5 h-5" />
              Activer la caméra / Ajouter des photos

              <input
                type="file"
                multiple
                accept="image/*"
                capture="environment"
                onChange={handlePhotoUpload}
                className="hidden"
              />
            </label>

            {photos.length > 0 && (
              <div className="grid grid-cols-2 md:grid-cols-4 gap-4">
                {photos.map((photo, index) => (
                  <img
                    key={index}
                    src={photo}
                    alt={`Preuve ${index + 1}`}
                    className="rounded-2xl h-40 w-full object-cover border"
                  />
                ))}
              </div>
            )}
          </div>
        </section>

        <section className="bg-white rounded-3xl shadow-lg p-6">
          <h2 className="text-2xl font-semibold mb-6">
            Validation électronique tactile
          </h2>

          <div className="grid grid-cols-1 lg:grid-cols-2 gap-6">
            <div>
              <p className="font-medium mb-3">
                Signature Agent
              </p>

              <div className="border rounded-2xl bg-white overflow-hidden">
                <SignatureCanvas
                  ref={signatureAgentRef}
                  penColor="black"
                  canvasProps={{
                    width: 500,
                    height: 220,
                    className: 'w-full bg-white',
                  }}
                />
              </div>

              <button
                onClick={() => signatureAgentRef.current.clear()}
                className="mt-4 bg-black text-white px-4 py-2 rounded-2xl"
              >
                Effacer signature agent
              </button>
            </div>

            <div>
              <p className="font-medium mb-3">
                Signature Responsable
              </p>

              <div className="border rounded-2xl bg-white overflow-hidden">
                <SignatureCanvas
                  ref={signatureResponsableRef}
                  penColor="black"
                  canvasProps={{
                    width: 500,
                    height: 220,
                    className: 'w-full bg-white',
                  }}
                />
              </div>

              <button
                onClick={() => signatureResponsableRef.current.clear()}
                className="mt-4 bg-black text-white px-4 py-2 rounded-2xl"
              >
                Effacer signature responsable
              </button>
            </div>
          </div>
        </section>

        <section className="bg-white rounded-3xl shadow-lg p-6">
          <div className="flex items-center gap-3 mb-6">
            <FileText className="w-6 h-6" />

            <h2 className="text-2xl font-semibold">
              Transmission du rapport
            </h2>
          </div>

          <div className="space-y-4">
            <input
              type="email"
              value={email}
              onChange={(e) => setEmail(e.target.value)}
              className="w-full border rounded-2xl p-4"
            />

            <button
              onClick={envoyerRapport}
              className="bg-black text-white rounded-2xl px-6 py-4 font-semibold"
            >
              Envoyer le rapport PDF
            </button>

            {rapportEnvoye && (
              <div className="bg-green-100 text-green-800 rounded-2xl p-4 flex items-center gap-3">
                <CheckCircle2 className="w-5 h-5" />
                Rapport envoyé avec succès
              </div>
            )}
          </div>
        </section>
      </main>
    </div>
  )
}
