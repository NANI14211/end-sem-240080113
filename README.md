import React, { useEffect, useState } from "react";

export default function StudentList() {
  const [students, setStudents] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    fetch("https://dummyjson.com/users")   // Dummy API
      .then((res) => res.json())
      .then((data) => {
        setStudents(data.users);           // Extract "users" array
        setLoading(false);
      })
      .catch((err) => {
        setError("Failed to fetch student data");
        setLoading(false);
      });
  }, []);

  if (loading) return <h2>Loading...</h2>;
  if (error) return <h2>{error}</h2>;

  return (
    <div style={{ display: "flex", flexWrap: "wrap", gap: "20px" }}>
      {students.map((stu) => (
        <div
          key={stu.id}
          style={{
            border: "1px solid #ccc",
            padding: "20px",
            width: "250px",
            borderRadius: "10px",
            background: "#f9f9f9"
          }}
        >
          <h3>{stu.firstName} {stu.lastName}</h3>
          <p><b>Age:</b> {stu.age}</p>
          <p><b>Email:</b> {stu.email}</p>
        </div>
      ))}
    </div>
  );
}
# end-sem-240080113
