# unionallocation'use client'
import { useState } from 'react'

export default function Home() {
  const [value, setValue] = useState<number | ''>('')

  return (
    <main className="flex min-h-screen flex-col items-center justify-center p-8 bg-gray-50">
      <h1 className="text-3xl font-bold mb-6">Union Calculator Clone</h1>
      
      <input
        type="number"
        value={value}
        onChange={(e) => setValue(e.target.value === '' ? '' : Number(e.target.value))}
        placeholder="Enter amount"
        className="border rounded p-2 text-black"
      />

      {value !== '' && (
        <div className="mt-4">
          <p className="text-lg">Result: {value * 2}</p>
        </div>
      )}
    </main>
  )
}# unionallocation
