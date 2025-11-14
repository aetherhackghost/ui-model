import { useState } from "react";
import { motion } from "framer-motion";

export default function AshaConnectFrontpage() {
  const [code, setCode] = useState("");
  const [error, setError] = useState("");
  const [portal, setPortal] = useState("");
  const [showDashboard, setShowDashboard] = useState(false);

  const handleSubmit = () => {
    if (!/^\d{6}$/.test(code)) {
      setError("Please enter a valid 6-digit code");
      return;
    }
    if (!portal) {
      setError("Please select a portal (ASHA Worker, Doctor, or Caretaker)");
      return;
    }
    setError("");
    setShowDashboard(true);
  };

  // Reusable demo dashboard for all portals
  const renderDashboard = () => {
    const commonInfo = (
      <div className="grid grid-cols-2 md:grid-cols-3 gap-6 text-left text-gray-200">
        <div className="bg-white/10 p-4 rounded-xl">
          <h3 className="font-semibold text-emerald-300 mb-2">Name</h3>
          <p>Demo Patient</p>
        </div>
        <div className="bg-white/10 p-4 rounded-xl">
          <h3 className="font-semibold text-emerald-300 mb-2">Age</h3>
          <p>28 Years</p>
        </div>
        <div className="bg-white/10 p-4 rounded-xl">
          <h3 className="font-semibold text-emerald-300 mb-2">Category</h3>
          <p>Pregnant Woman</p>
        </div>
        <div className="bg-white/10 p-4 rounded-xl">
          <h3 className="font-semibold text-emerald-300 mb-2">Last Visit</h3>
          <p>Nov 1, 2025</p>
        </div>
      </div>
    );

    if (portal === "ASHA Worker") {
      return (
        <motion.div
          initial={{ opacity: 0, y: 40 }}
          animate={{ opacity: 1, y: 0 }}
          transition={{ duration: 1 }}
          className="relative z-10 bg-white/10 backdrop-blur-md p-10 rounded-3xl shadow-2xl max-w-3xl text-center"
        >
          <h2 className="text-4xl font-extrabold mb-4 text-emerald-300">
            ASHA Worker Dashboard
          </h2>
          <p className="text-gray-300 mb-8 text-sm uppercase tracking-widest">
            Patient Code: {code}
          </p>
          {commonInfo}

          {/* ASHA: Add Checkup Details */}
          <div className="mt-6 bg-white/10 p-4 rounded-xl text-left">
            <h3 className="font-semibold text-emerald-300 mb-2">Add Checkup Details</h3>
            <textarea
              placeholder="Enter today's checkup notes, vitals, symptoms..."
              className="w-full p-3 rounded-xl bg-white/20 border border-white/30 text-gray-200 h-32"
            />
            <button className="mt-4 bg-emerald-400 hover:bg-emerald-500 text-black font-semibold py-2 px-4 rounded-lg">
              Save Checkup
            </button>
          </div>

          {/* ASHA Visit Summary */}
          <div className="mt-6 bg-white/10 p-4 rounded-xl text-left">
            <h3 className="font-semibold text-emerald-300 mb-2">Visit Summary</h3>
            <p>Vitals recorded. AI suggests iron tablets and dietary improvement.</p>
          </div>

          <button
            onClick={() => setShowDashboard(false)}
            className="mt-10 bg-emerald-500 hover:bg-emerald-600 text-black font-semibold py-2 px-6 rounded-xl transition"
          >
            Back to Home
          </button>
        </motion.div>
      );
    }

    if (portal === "Doctor") {
      return (
        <motion.div
          initial={{ opacity: 0, y: 40 }}
          animate={{ opacity: 1, y: 0 }}
          transition={{ duration: 1 }}
          className="relative z-10 bg-white/10 backdrop-blur-md p-10 rounded-3xl shadow-2xl max-w-3xl text-center"
        >
          <h2 className="text-4xl font-extrabold mb-4 text-cyan-300">
            Doctor Dashboard
          </h2>
          <p className="text-gray-300 mb-8 text-sm uppercase tracking-widest">
            Reviewing patient code: {code}
          </p>
          {commonInfo}

          {/* Doctor AI Analysis + Editable Recommendation */}
          <div className="mt-6 bg-white/10 p-4 rounded-xl text-left">
            <h3 className="font-semibold text-cyan-300 mb-2">AI Analysis</h3>
            <p className="mb-4">AI flagged mild anemia.</p>
            <h3 className="font-semibold text-cyan-300 mb-2">AI Recommendation (Editable)</h3>
            <textarea
              defaultValue="Iron supplements, follow-up in 4 weeks."
              className="w-full h-28 bg-white/20 border border-white/30 text-gray-200 p-3 rounded-xl"
            />
            <div className="flex gap-3 mt-4">
              <button className="bg-cyan-400 hover:bg-cyan-500 text-black font-semibold py-2 px-4 rounded-lg">
                Save Changes
              </button>
              <button className="bg-white/20 hover:bg-white/30 text-white py-2 px-4 rounded-lg">
                Reset to AI Suggestion
              </button>
            </div>
          </div>

          <button
            onClick={() => setShowDashboard(false)}
            className="mt-10 bg-cyan-500 hover:bg-cyan-600 text-black font-semibold py-2 px-6 rounded-xl transition"
          >
            Back to Home
          </button>
        </motion.div>
      );
    }

    if (portal === "Caretaker") {
      return (
        <motion.div
          initial={{ opacity: 0, y: 40 }}
          animate={{ opacity: 1, y: 0 }}
          transition={{ duration: 1 }}
          className="relative z-10 bg-white/10 backdrop-blur-md p-10 rounded-3xl shadow-2xl max-w-3xl text-center"
        >
          <h2 className="text-4xl font-extrabold mb-4 text-blue-300">
            Caretaker Dashboard
          </h2>
          <p className="text-gray-300 mb-8 text-sm uppercase tracking-widest">
            Viewing patient code: {code}
          </p>
          {commonInfo}
          <div className="mt-6 bg-white/10 p-4 rounded-xl text-left">
            <h3 className="font-semibold text-blue-300 mb-2">Precautions & Medications</h3>
            <ul className="list-disc list-inside text-gray-200">
              <li>Give iron tablets daily after meals.</li>
              <li>Encourage green leafy vegetables and hydration.</li>
              <li>Return for next checkup in 4 weeks.</li>
            </ul>
          </div>
          <button
            onClick={() => setShowDashboard(false)}
            className="mt-10 bg-blue-500 hover:bg-blue-600 text-black font-semibold py-2 px-6 rounded-xl transition"
          >
            Back to Home
          </button>
        </motion.div>
      );
    }
  };

  if (showDashboard) {
    return (
      <div className="relative min-h-screen bg-gradient-to-br from-gray-900 via-black to-emerald-950 text-white flex flex-col items-center justify-center overflow-hidden">
        <motion.div
          className="absolute inset-0 bg-gradient-to-r from-emerald-600/20 via-cyan-600/20 to-blue-800/20"
          animate={{ opacity: [0.5, 0.8, 0.5] }}
          transition={{ duration: 6, repeat: Infinity }}
        />
        {renderDashboard()}
      </div>
    );
  }

  return (
    <div className="relative min-h-screen flex items-center justify-center text-white overflow-hidden">
      {/* Futuristic background image */}
      <div
        className="absolute inset-0 bg-cover bg-center"
        style={{
          backgroundImage:
            "url('https://images.unsplash.com/photo-1559757175-5700dde675bc?auto=format&fit=crop&w=1950&q=80')",
          filter: "brightness(0.4) blur(2px)",
        }}
      />

      {/* Animated overlay */}
      <motion.div
        className="absolute inset-0 bg-gradient-to-r from-emerald-600/30 via-cyan-600/30 to-blue-800/30"
        animate={{ opacity: [0.6, 0.9, 0.6] }}
        transition={{ duration: 6, repeat: Infinity }}
      />

      <motion.div
        initial={{ opacity: 0, y: 40 }}
        animate={{ opacity: 1, y: 0 }}
        transition={{ duration: 1 }}
        className="relative z-10 bg-white/10 backdrop-blur-md p-10 rounded-3xl shadow-2xl max-w-lg w-full text-center"
      >
        <h1 className="text-5xl font-extrabold mb-4 bg-gradient-to-r from-cyan-300 via-emerald-300 to-blue-400 bg-clip-text text-transparent">
          ASHA_Connect
        </h1>
        <p className="text-gray-300 mb-8 text-sm uppercase tracking-wide">
          AI-Enabled Rural Health Portal
        </p>

        {/* Role Selection */}
        <div className="flex justify-center gap-3 mb-6">
          {["ASHA Worker", "Doctor", "Caretaker"].map((r) => (
            <button
              key={r}
              onClick={() => setPortal(r)}
              className={`px-4 py-2 rounded-xl border border-white/30 text-sm font-semibold transition ${
                portal === r
                  ? "bg-emerald-500 text-black"
                  : "bg-white/10 hover:bg-white/20 text-white"
              }`}
            >
              {r}
            </button>
          ))}
        </div>

        {/* Patient Code Input */}
        <div className="mb-6">
          <input
            value={code}
            onChange={(e) => setCode(e.target.value)}
            placeholder="Enter 6-digit Patient Code"
            maxLength={6}
            className="w-full p-3 text-center rounded-xl bg-white/20 border border-white/30 text-lg text-emerald-200 tracking-widest outline-none focus:ring-2 focus:ring-emerald-400"
          />
          {error && <p className="text-red-400 text-sm mt-2">{error}</p>}
        </div>

        <button
          onClick={handleSubmit}
          className="w-full bg-emerald-400 hover:bg-emerald-500 text-black font-semibold py-3 rounded-xl transition"
        >
          Continue
        </button>

        <p className="mt-8 text-xs text-gray-500">
          © 2025 ASHA_AI — Predict | Prevent | Empower
        </p>
      </motion.div>
    </div>
  );
}
# ui-model
